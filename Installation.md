## Install Steps (Normal)

### Prerequisites

* [Bundler](http://bundler.io/)
* [PosgtresSQL](http://www.postgresql.org/)
* [NPM](https://www.npmjs.com/get-npm)
* An Amazon S3 bucket for ticket files

1) Clone the repository into your projects directory
```bash
$ git clone git@github.com:seatshare/seatshare-rails /path/to/seatshare-rails`
```
2) Install the required gems.
```bash
$ bundle install
```
3) Install the required JavaScript assets.
```bash
$ npm install
```
4) Create a `.env` file and add environment variables
```bash
$ cp .env-dist .env
$ vim .env
```
5) Create a `config/database.yml` and add your PostgreSQL credentials if necessary.
```bash
$ cp config/database.yml.dist config/database.yml
$ vim config/database.yml
```
6) Create the development and test databases and seed the initial data
```bash
$ rake db:setup
```
7) Run the Rails server to bring up the application
```bash
$ rails server
```

## Install Steps (Docker)

### Prerequisites

* [Docker and Compose](https://docs.docker.com/compose/install/#prerequisites)
* An Amazon S3 bucket for ticket files

**Note:** This documentation is incomplete.

1) Create a `.env` file and add environment variables
```bash
$ cp .env-dist .env
$ vim .env
```
2) Create a `config/database.yml` and add your PostgreSQL credentials if necessary.
```bash
$ cp config/database.docker.yml config/database.yml
```
3) Bring up Docker containers
```bash
docker-compose up -d
```
4) Set up databases
```bash
docker exec -it seatshare-web /bin/bash
cd /app
bundle exec rake db:setup
exit
```
5) Install npm packages (not yet documented)

## Recommended: Run Guard

[Guard](https://github.com/guard/guard) is an automated live-reload and test runner. It saves you from accidentally breaking the build as well as simplifies local development by automatically refreshing your running browser when a file changes. It is installed as part of the default development bundle.

```bash
$ bundle exec guard
``` 

## Optional: Run MailCatcher

[MailCatcher](http://mailcatcher.me/) is a useful tool for debugging email layout and deliverability issues. It runs by intercepting any outbound email from your development environment and sending it a web browser (typically available at http://localhost:1080/). If you provide set any value for the `USE_MAILCATCHER` environment variable, the application will route it accordingly. You will need to remember to start MailCatcher along with your application to use it.

```bash
$ gem install mailcatcher
$ mailcatcher
```

### Environment Variables

You will use the [Dotenv](https://github.com/bkeepers/dotenv) as explained in step 4 above to create a `.env` file for the required environment variables in local development. The following are used within the application:
* `ADMIN_API_KEY` - Simple API key for allowing dashboard access
* `SEATSHARE_S3_KEY` - S3 credentials to use for storing ticket files
* `SEATSHARE_S3_SECRET` - S3 credentials to use for storing ticket files
* `SEATSHARE_S3_BUCKET` - Bucket name to use for storing ticket files
* `SEATSHARE_S3_PUBLIC` - Public address for S3 downloads
* `TWILIO_ACCOUNT_SID` - Account identifier for Twilio
* `TWILIO_AUTH_TOKEN` - Authentication token for Twilio
* `TWILIO_OUTBOUND_NUMBER` - Outbound phone number for Twilio

### Development Only
* `USE_MAILCATCHER` - If set to any value, emails are routed to MailCatcher in development

### Production Only
* `MANDRILL_SMTP_USER` - User identifier for Mandrill
* `MANDRILL_SMTP_PASS` - API key for Mandrill
* `MANDRILL_SMTP_HOST` - Hostname to use with Mandrill
* `GOOGLE_ANALYTICS_ID` - Google Analytics profile identifier
* `MIXPANEL_API_KEY` - API key for Mixpanel