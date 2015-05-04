The alerting component lets you define thresholds for any metric collected by stagemonitor like for example the request
response times or the rate of error-level logs.

To get started you don't need any backend. Just add a dependency to `stagemonitor-alerting`. After restarting your
server, the in browser widget now has a "Alerts" tab.

# Alerting in clustered environments
If your application runs on multiple servers, you probably don't want to be spammed by duplicate alerts.
Stagemonitor automatically deduplicates alerts if it is connected to elasticsearch (`stagemonitor.elasticsearch.url`).

# Create Check
Navigate to the 'Alerts' tab of the in browser widget and click on the 'Checks' pill. Clicking on the add button opens a
modal where you can create a check.

# System status
Navigate to the 'Alerts' tab of the in browser widget to see the overall system status and currently open incidents.
To view details of the incidents, click on the details button in the incidents table. Here you can see which check has
failed and what the current value of the target is.

# Manage Subscriptions
To add subscriptions (channels that are used for notifications) click the 'Add' button on the Status page of the 'Alerts' tab.

## Emails
If you want to receive email notifications, first go to the 'Alerting Configuration' section of the 'Configuration' tab
and enter the credentials of your SMTP server.

## Pushbullet
[Pushbullet](http://www.pushbullet.com) is a service you can use to receive notifications on your smartphone or desktop.
Enter your Pushbullet api token as the 'Target' in the 'Add Subscription' dialog.

## Custom Alerter
Look at the Javadoc of the [Alerter](https://github.com/stagemonitor/stagemonitor/blob/master/stagemonitor-alerting/src/main/java/org/stagemonitor/alerting/alerter/Alerter.java)
interface for how to create a custom Alerter.
