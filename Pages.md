## Current pages roadmap

Parent route should be definitive about their feature, while child route should extend those feature.
| parent route | child route | feature | status | notes |
| ------------ | ----------- | ------- | ------ | ----- |
| `/`          |             | release calendar | planned | api needed |
| `/title`     | `/`         | advanced search with filters | planned | api needed |
|              | `/[id]`     | title detailed page | planned | api needed |
| `/user`      | `/`         | on logged in: redirect to current user profile, else to homepage | planned | api needed |
|              | `/[slug]`   | user profile page, showcasing their library | planned | api needed |
|              | `/[slug]/stats` | user stats (e.g. total spent, total titles, etc.) | planned | |
| `/settings`  | `/`         | main website setting (e.g. displays, naming, etc.) | planned | |
|              | `/account`  | account setting | planned | |
| `/login`     | `/`         | user login page | partially complete | api needed for handling form |
| `/register`  | `/`         | new user register page | partially complete | api needed for handling form |
| `/forget`    | `/`         | user forget password page | partially complete | api needed for handling form |
| `/stats`     | `/`         | site-wide stats for titles | planned | |
| `/listing`   | `/`         | books listing on various site | planned |