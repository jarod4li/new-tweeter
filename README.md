# Tweeter

Tweeter is a Twitter-style social network with a **React + TypeScript** frontend and a **serverless AWS backend** (API Gateway, Lambda, DynamoDB and S3). Users can register with a profile picture, post statuses, follow other users, and scroll through an infinitely paging feed and story.

Built for BYU's CS 340 (Software Design), where the focus is clean architecture: separation of concerns, design patterns and testability.

<!-- Screenshots: add images to docs/ and uncomment
![Feed](docs/feed.png)
![Profile](docs/profile.png)
-->

## Features

- **Accounts:** register with an image upload, then log in and log out. Passwords are hashed with **bcrypt**.
- **Sessions:** auth tokens with a **90-minute sliding expiry**. Every request refreshes the token, and expired sessions are deleted.
- **Statuses:** post to your story. Each post is also copied into the feed of everyone who follows you, so feeds load with a single query.
- **Social graph:** follow and unfollow, plus follower and followee lists and counts.
- **Infinite scroll:** feeds, stories and user lists all load in pages, using DynamoDB's cursor-based pagination.

## Architecture

```
┌──────────────────────── tweeter-web (React) ────────────────────────┐
│  Components ──▶ Presenters (MVP) ──▶ Services ──▶ ServerFacade      │
└──────────────────────────────────┬──────────────────────────────────┘
                                   │ JSON over HTTPS (request/response DTOs)
┌──────────────────────────────────▼─────────────── tweeter-server ───┐
│  API Gateway ──▶ ~15 Lambda handlers ──▶ Services ──▶ DAO interfaces│
│                                                          │          │
│                                    DAOFactory ──▶ DynamoDB DAOs     │
│                                                   S3 image DAO      │
└─────────────────────────────────────────────────────────────────────┘
         ▲
         └── tweeter-shared: domain models, DTOs and request/response types,
             used by both sides (deployed to Lambda as a layer)
```

The project is an npm workspace with three packages:

| Package | Contents |
|---|---|
| `tweeter-web` | The React 18 single-page app, using Vite, React Router, React Bootstrap and Font Awesome |
| `tweeter-server` | The Lambda handlers, services and data access layer |
| `tweeter-shared` | Shared models: `User`, `Status`, `AuthToken`, their DTOs, and the typed request/response classes |

### Design decisions

- **Model-View-Presenter on the frontend.** React components only render. All logic lives in presenter classes (`LoginPresenter`, `FeedPresenter`, `PostStatusPresenter` and others), so it can be unit-tested without rendering anything. Paging logic shared by the feed, story, follower and followee lists sits in one generic `PagedItemPresenter<T, U>` base class.
- **A shared type package.** The client and server compile against the same models and request/response types, so a change to the API contract becomes a type error on both sides.
- **The Abstract Factory pattern for data access.** Services depend only on DAO interfaces (`UsersDAO`, `FollowsDAO`, `FeedsDAO` and others). A `DAOFactory` supplies the DynamoDB and S3 implementations, so the database could be swapped without touching business logic.
- **Fan-out on write.** Posting a status writes it to the author's `stories` table and to every follower's `feeds` table. Reads, which happen far more often than writes, stay a single query.
- **A thin Lambda layer.** Each handler just builds a service and translates between the request/response types and the service call. The shared package and the dependencies are deployed once, as a Lambda layer.

### Data model (DynamoDB)

| Table | Holds |
|---|---|
| `users` | Profile, hashed password, follower and followee counts |
| `sessions` | Auth token → user alias, last-used timestamp |
| `follows` | Follower → followee edges, with the `follows_index` GSI for the reverse lookup |
| `stories` | Each user's own posts, sorted by timestamp |
| `feeds` | Each user's home feed (fan-out copies), sorted by timestamp |

Profile images are stored in **S3**.

## Tech stack

**Frontend:** React 18, TypeScript, Vite, React Router 6, React Bootstrap, Font Awesome
**Backend:** AWS Lambda (Node.js), API Gateway, DynamoDB (AWS SDK v3), S3, bcrypt
**Testing:** Jest, React Testing Library, mocked services and presenters

## Tests

Presenters, services, the network layer and key components all have unit tests in `tweeter-web/test`:

- `PostStatusPresenter` and `AppNavbarPresenter`: the logic, with the view and service mocked
- `PostStatus` and `Login`: component behavior with React Testing Library
- `ServerFacade` and `StatusService`: the client network layer

```bash
cd tweeter-web && npm test
```

## Running locally

```bash
npm install                       # installs the workspace
cd tweeter-shared && npm run build
cd ../tweeter-web && npm run build && npm start
```

The frontend calls a deployed API Gateway endpoint. To deploy the backend to your own AWS account, build `tweeter-server`, upload the Lambda layer and functions (see `updateLambdasAndLayers.sh`), and create the DynamoDB tables and S3 bucket listed above.
