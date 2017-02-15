Preside 10.8.0's Email Centre has a concept of email sending **Service providers**. Service providers are used to *send email*. The core comes with a standard SMTP service provider baked in and you can configure this with standard SMTP server settings.

This extension provides a new **Mailgun** service provider which enables Preside to send emails using Mailgun's API, rather than SMTP. To configure it, go to **Email centre** / **Settings** and find the **Mailgun** tab:

![Screenshot showing service provider configuration](https://github.com/pixl8/preside-ext-mailgun/blob/stable/docs/images/mailgun-provider-settings.jpg)

You must configure your Mailgun API key and optionally provide a default site and turn on test mode to ensure no emails are actually delivered (ideal for testing).

Notice how, if you have more than one site in your preside application, you can provide global defaults and override those defaults per site.

