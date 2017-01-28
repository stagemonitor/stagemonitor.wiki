The alerting component lets you define thresholds for any metric collected by stagemonitor like for example the request
response times or the rate of error-level logs.

To get started you don't need any backend. Just add a dependency to `stagemonitor-alerting`. After restarting your
server, the in browser widget now has a "Alerts" tab.

![alerts-tab](https://cloud.githubusercontent.com/assets/2163464/22396854/3948504c-e564-11e6-832e-cdacdfb18ff1.png)

# Alerting in clustered environments
If your application runs on multiple servers, you probably don't want to be spammed by duplicate alerts.
Stagemonitor automatically deduplicates alerts if it is connected to elasticsearch (`stagemonitor.elasticsearch.url`).

# Create Check
Navigate to the 'Alerts' tab of the in browser widget and click on the 'Checks' pill. Clicking on the add button opens a
modal where you can create a check.

![add-check-modal](https://cloud.githubusercontent.com/assets/2163464/22396850/1b5eb544-e564-11e6-906c-be733bcd8ec3.png)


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
