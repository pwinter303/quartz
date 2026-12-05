---
title: EMail
tags: []
category: Computer
subcategory: Cloud, Servers & DevOps
publish: true
---
## Migrating from Yahoo to Gmail
- Export contacts as CSV in Yahoo, then in Gmail open Contacts page, and import, then do Merge and Fix
- Export calendar as ics in Yahoo, them in Gmail open Calendar and import (select the calendar that you want use)


## Cleaning up Promotional eMails in Yahoo
- the yahoo_promo_sweeper.py was written by kiro-cli in Nov 2026 and works really well
- email-cleaner command actually empties the yahoo TRASH folder... this is needed because if you have 10k+ emails to be deleted the Online EMPTY function just spins
- The email-cleaner is a github download - [github](https://github.com/darcodev/email-cleaner) 
	- it was installed via:  pipx install git+https://github.com/darcodev/email-cleaner.git
	- follow the steps on the github link above.. you need to create an .env file, then create an application password in yahoo, also pipx installs the software in ~/.local/bin/ but the .env file gets stored where you will run the command (I put it in ~/Scripts/email-cleaner)
	- I did have to install via:
		- brew install pipx 
		- pipx ensurepath
- COMMANDS to RUN (on 2021 Macbook pro):
`cd ~/Scripts/email-cleaner
python3 yahoo_promo_sweeper.py --older-than 85 --repeat --max-passes 10
email-cleaner clean --folder Trash --all --older-than 0 --permanent --yes
`
## Yahoo Spam
- I had a "Filter" in Yahoo that moved messages to POSSIBLE SPAM based on criteria below. But it doesn't seem to work; every zillow message and dyc message would go to POSSIBLE SPAM... so I disabled it
	- FROM: "Does Not Contain"
		- linkedin, factoryfiveracing, zillow, oldcolonysa, etrade, boattrader,  duxburyyacht, stellwagen cahoon, civicplus
	- BODY: "Contains"
		- unsubscribe

## Services for Sending eMail

- 2021-03: Final Notes
  - AWS SES was a mess\....
  - SendInBlue: Sooooooooo easy\... after spending 5 hours on AWS\... in 10 minutes\... I had an email sent from SendInBlue\.....
  - 2021-04-15: all the changes are made to .env file\....
- Considerations\...
  - Wordpress integration
  - hopefully free for low volumes\...
  - No limit on contacts/subscribers\.... want one that is just based on volume of emails
  - Laravel Integration
  - SubAccounts\... manage all your domains in one dashboard, consolidated billing
  - Other??
- I used zoho for the todogiant email
- [List of SMTP Services](https://www.wpoven.com/blog/free-smtp-servers-sending-emails/) great list, has pricing, includes Mailgun/AWS SES etc..
- Amazon Simple Email Service (SES): 2021-03: started with the setup, added entries to NameCheap and verified domains. I can send test emails but they denied my request to allow me to send regular email volumes\... Sandbox/test setup can only send 200 a day.. May be able to supply more information (eg: sample email, volumes, etc)\... but seems like a pain
- [Postmark](https://postmarkapp.com/transactional-email) \$10/month for 10k
- [Mailgun](https://www.mailgun.com/) 3 month free trial\...
- [Set Up your own SMTP Server Things to Consider](https://www.socketlabs.com/blog/setup-smtp-server/) Eye opening article\... sounds fairly easy to install smtp but also sounds like there are a lot of downfalls to it\...
- [SendInBlue](https://www.sendinblue.com/pricing/?tap_a=30591-fb13f0&tap_s=689691-37cd60): Wordpress integration, 300 eMails a day, \$25/mo no limit per day 10k/month;
  - [GitHub Option1](https://github.com/juanparati/Sendinblue) 14 Stars; [How to](https://www.itsolutionstuff.com/post/how-to-send-mail-using-sendinblue-in-laravelexample.html?ref=laravelnews)
  - Looks like there is good Laravel 8 support
- [PepiPost](https://www.pepipost.com/features/email-api/): Wordpress integration, 100 eMails a day, \$17/mo 10k/month; eMail API
  - [GitHub](https://github.com/pepipost/pepipost-laravel-driver) 2 stars
- [Mailjet](https://www.mailjet.com/pricing/?tap_a=25852-4bddf6&tap_s=725706-c029da&aff=725706-c029da): Wordpress integration, 200 eMails a day, \$10/mo 10k/month; eMail API\... uses Mailgun API.. Easier integration?
  - [GitHub](https://github.com/mailjet/mailjet-apiv3-php) 194 stars

## Services for Forwarding eMail

- [Steps for setting up \"Send As\" in gmail](https://youtu.be/MEheS8gM4Xs) This allows you to send email from your regular gmail account but make it look like it came from your custom domain eg: paul@stocks.paulwinter.co
- [ForwardEmail](https://forwardemail.net/) Open source\... forwards email to gmail account\... set this up for stocks.paulwinter.co so any mail sent to that domain will get forwarded my gmail account\... Not sure how this relates to using SendInBlue ?????????

## Sending from Laravel

- Laravel 8: \"The API based drivers such as Mailgun and Postmark are often simpler and faster than sending mail via SMTP servers. Whenever possible, we recommend that you use one of these drivers\" They also support SES
- Look into Mailhog\... this is a \"fake\" smtp service that can be used for testing\...

## Types of eMail

- The first type i.e bulk emails are the ones where you can send mass emails to multiple users (list of subscribers) all at once.
- The second type of email is the transactional emails that are sent to individual recipients and it is one to one communication- based on the recipient's activity. Moreover, it is the recipient who triggers the email to be sent in their direction.
