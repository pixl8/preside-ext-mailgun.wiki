In order for the Preside Email Centre to keep up to date with bounces, deliveries, etc. you should configure it to post notifications to the `/mailgun/hooks/` endpoint for your site (important trailing slash).

If your site's domain was `www.test.com`, you would configure your domains in Mailgun to post hooks to: `https://www.test.com/mailgun/hooks/`. 

See screenshot below for an exmple:

![Screenshot showing webhook configuration in Mailgun](https://github.com/pixl8/preside-ext-mailgun/blob/stable/docs/images/mailgun-hooks-settings.jpg)

Notice how not all the hooks are setup. The Preside email system has click tracking and open tracking built in and so these are not needed in Mailgun. However, if you want to use Mailgun's open and click tracking you are free to do so and enabling the webhooks will also keep Preside notified of those events.