### Pre-requisites

* [Bundler](http://bundler.io/)
```bash
$ gem install bundler
```
* [Bower](http://bower.io/)
```bash
$ npm install bower -g
```
* [PosgtresSQL](http://www.postgresql.org/)
```bash
$ brew install postgresql
```
* An Amazon S3 bucket for ticket files
 
### Install Steps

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
$ bower install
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

### Recommended: Run Guard

[Guard](https://github.com/guard/guard) is an automated live-reload and test runner. It saves you from accidentally breaking the build as well as simplifies local development by automatically refreshing your running browser when a file changes. It is installed as part of the default development bundle.

```bash
$ bundle exec guard
``` 

### Optional: Run MailCatcher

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
* `SIMPLE_FORM_API_TOKEN` - The private API token for a Simple Form instance
* `SIMPLE_FORM_FORM_API_TOKEN` - The public API token for a Simple Form instance
* `SODA_USERNAME` - Username for SODA from XML Team
* `SODA_PASSWORD` - Password for SODA from XML Team
* `SODA_ENVIRONMENT` - Either `development` or `production`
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