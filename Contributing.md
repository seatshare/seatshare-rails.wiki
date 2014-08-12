## User Stories

- GitHub Issues serve as a the primary repository for user stories, as well as bug reports
- Future iterations will call a more robust sprint planning setup (PivotalTracker, etc.)
- Categorize issues based on target milestone (e.g. "Working Prototype" or "Commerce Release")
- Pull requests don't require a related issue, but make note of bugs as soon as you see them

## UI / UX

- Use Bootstrap's built-in elements as much as possible until we have a new design and styleguide

## Testing

- The application uses `Test::Unit` for basic integration and unit testing.
- You can execute the test suite with `bundle exec rake test`

## Pull Requests

- Avoid direct commits to master
- Pull requests can be approved for inclusion into master by any contributor

## Deployment

- Deploy to staging server for final sanity checks
- Deploy to production server after pull requests are accepted