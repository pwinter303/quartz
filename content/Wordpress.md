---
title: Wordpress
tags: []
category: Computer
subcategory: Web, CMS & Applications
publish: true
---
## Admin

- [My Admin](https://in59minutes.com/wp-admin)

## Problems & Solutions

- Test
- Generated Thumbnails not visible. I guess this is the way it works. When an image is uploaded WP generates a number of different size images. They are stored in the same folder as the uploaded image, and they are recorded in the postmeta mysql table. These generated images are used by the themes and in responsive; BUT, they are not displayed in the media section of wordpress.
- Jetpack cannot connect. 403 error on xmlrpc.php file
  - Solution: Got this from: [Post](https://edbinx.com/wordpress/solve-jetpack-site-inaccessible-403-error-xmlrpc-php-wordpress-13210.html)
  - If you make the change to .htaccess (below) then also get this plugin (which limits some of the methods in xmlrpc.php which hackers can exploit): Disable XML-RPC
  - .HTACCESS Change for JetPack

<!-- -->

    <FilesMatch "xmlrpc\.php$">
    Satisfy Any
    Allow from all
    </FilesMatch>

- Cant add new users. Go to: Settings \| Network Settings. Make sure \"Allow site administrators to add new users to their site via the \"Users → Add New\" page\" Is enabled

## Plugins

- Easy Digital Download
- Akismet Anti-Spam
- Disable XML-RPC
- Jetpack by WordPress.com
- Wordfence Security

## Payment Gateway for EDD

- [Github Stripe](https://github.com/carriercomm/edd-stripe-gateway) Free version
- Stripe exists on EDD Created Plugin - \$89
- BitCoin EDD [GitHub](https://github.com/cryptoapi/Bitcoin-Easy-Digital-Downloads)

## Fresh Install - Multisite

- Download, Untar, Move files to /var/www/html/wordpress, create database, create user, run install by going to URL
- enable multisite
- add following to wp-config.php before the \"Happy Blogging\" comment

<!-- -->

    /*  PLW - 2017-04-30   - BEGIN   */
    /* Multisite */
    define( 'WP_ALLOW_MULTISITE', true );

    define('MULTISITE', true);
    define('SUBDOMAIN_INSTALL', true);
    define('DOMAIN_CURRENT_SITE', 'in59minutes.com');
    define('PATH_CURRENT_SITE', '/');
    define('SITE_ID_CURRENT_SITE', 1);
    define('BLOG_ID_CURRENT_SITE', 1);

    define( 'COOKIE_DOMAIN', '' );

    /*  PLW - 2017-04-30   - END     */

- Then follow the additional setup here: [MultiSite Admin](https://codex.wordpress.org/Multisite_Network_Administration)

## Wordpress: eCommerce

[[In59minues_Research]] This contains a lot of information related to eCommerce, Shopping Carts, Affiliates, etc

## Installation Instructions for AWS Amazon

- This would work for any linux / mac box
- [Click](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/hosting-wordpress.html)

## Allow Plugin, Theme Installs without FTP

- Did this in 2022-10 when I did a fresh install\...
- Set Apache as Owner: `sudo chown -R apache:apache /var/www/html/wordpress/wp-content/`
- Change wp-config.php to do direct updates (add this at the bottom): `define('FS_METHOD','direct');`
- To Return it to more secure version: `You can set it back to sudo chown -R root:root /var/www/html/wordpress/wp-content/`
- OLD NOTES\.....
- Change ownership of the folder that holds wordpress to apache. This will allow apache to do the installs.
  - sudo chown -R apache:apache /var/www/html/in59minutes/wp-content/
  - NOTE: if there are any problems set it back to ec2-user (like the other directories)
- Note.. you must apply this to each new theme/plugin that is uploaded outside of the admin page.
- NOTE: the change to wp-config.php below shouldn't be needed because WP will check to see if it can write to wp-content
- Change wp-config.php to do direct updates (add this at the bottom): `define('FS_METHOD','direct');`
- After doing the updates you can set it back to
  - sudo chown -R root:root /var/www/html/in59minutes/wp-content/

## Upgrade Instructions for Unix

- As an alternative see above on upgrading and adding plugins
- [Instructions](http://codex.wordpress.org/UNIX_Shell_Skills) See the section called: \"Upgrading WordPress from the Shell\"
  - Used this on 2016-03-18 on in59minutes - took about 15 minutes and didn't have any problems
  - Used this on 2014-11-26 on AWS and it worked great.

## Themes

- Child Themes\... How to update a file.. Critical [Click](http://codex.wordpress.org/Child_Themes)

## Get Pretty Permalinks to Work

- This needs to be added to httpd.conf and restart apache.. this tells apache to allow .htaccess to override httpd.conf

<!-- -->

    ### Needed for Wordpress Pretty PermaLinks
    <Directory /var/www/html/todogiant.com/src/blog/>
         #add the following setting to allow .htaccess in your web dir to work
         AllowOverride All
    </Directory>

# Wordpress: Easy Digital Download Themes

- Using a theme from ThemeForest on multiple subdomains: [License](http://themeforest.net/forums/thread/is-single-license-good-for-wpmu-installations-or-extended-license/125440)
- things to look for: support, documentation, used by many, active development/support, responsive, retina (?), Reviews, Comments
- my favorites
  - [SquareCode](http://themeforest.net/item/squarecode-premium-wordpress-theme/8219662?ref=mordauk) \$55, Supports Multi Author (aka MarketPlace), Documentation is Fantastic, 12m support, tons of features.. BUT.. no horizontal menu
    - [Support](https://cr3ativ.com/squarecode-wp-documentation)
  - [marketify](http://themeforest.net/item/marketify-marketplace-wordpress-theme/6570786?ref=mordauk) - supports multiple vendors, setup to be like themeforest
    - [Support](http://docs.astoundify.com/)
  - [HumbleShop](http://themeforest.net/item/humbleshop-minimal-easy-digital-downloads-theme/6449142?ref=mordauk) A lot of PlugIn compatability, Responsive, Like this one
    - Couldn't Find Support or Documentation
  - [Scorilo](http://www.wowthemes.net/themes/scorilo/) [Demo](http://www.wowthemes.net/scorilo/) \$49
    - \[<https://wowthemesnet.estreamdesk.com/FAQ>, Forum\]
    - 2017/05/12 - I really like this one. \$49 for single domain. Or you can signup for \$89 1 year membership which entitles you to all their themes and they can be run on all your domains. And you are entitled to upgrades forever.

<!-- -->

- on the fence
  - [Make](https://thethemefoundry.com/wordpress-themes/make/) Free OpenSource, \$299 to sell unlimited, no release dates
  - [Shoppette](https://easydigitaldownloads.com/themes/shoppette/#edd_purchase_231237) Tied into EDD or offered by them, support forum, license to cover 2-5 sites (or 1)
  - [Lattice](https://easydigitaldownloads.com/themes/lattice/#edd_purchase_168363) - Same as Shoppette
  - [DigitalStore](https://easydigitaldownloads.com/themes/digital-store/)- Same as Shoppette, Can buy it for \$8 donation (coffee for developers)
  - [SerenityShop](http://themeforest.net/item/serenityshop-edd-easy-digital-downloads-theme/6519225?ref=mordauk)
- themes I've looked at but didnt love
  - bernate - too minimalist.. seems geared to music
  - DW Argo - last release was May, tailored to magazines,
  - Gather - Looks like pinterest
  - Stocky - think stock photo site. may be good to sell photos (?)
  - Quota - Minimalist
  - Volytil - Looks like basic WP
  - Mina-Olen
  - Tatva - IdeaBox
  - SmartShop - IdeaBox
  - TenderShop - last update Feb. Does look good for Mobile
  - Forelight
  - TwentyTwelve EDD - Free on Github
  - Spiffy - 404
  - Fundify - crowd funding, 404
  - CrowdPress - crowd funding, 404
  - Franklin - crowd funding
  - ThemeShop - blocked at work
  - [Restored](http://themeforest.net/item/restored-wp-ecommerce-for-easy-digital-downloads/2348807) \$58 - This was one of my favorites but they are not responsive.

# Wordpress: Capturing eMail

- [Great write-up on capturing email addresses and getting them into Mailchimp](https://en.support.wordpress.com/mailchimp/)
- Capturing eMail.. seems harder than it should be\... Mailchimp and Aweber allow you to easily embed form. Other options?

# Wordpress Research: Charging/Checkout/Shopping Cart

- [EasyDigitalDownloads](https://easydigitaldownloads.com/) Has Affiliate (but costs to Integrate \$59), Free, Simple But Looks Good, Great Documentation, WENT WITH THIS
  - [Free EDD AddOns](http://www.sellwithwp.com/15-free-easy-digital-downloads-add-ons/)
- [ecWid](http://www.ecwid.com/) Has Affiliate, Widget, Sell on WP or other Sites, Paypal, Stripe; Free for \<10 products, supports downloadables. Looks very nice!
- [iThemes](https://ithemes.com/exchange/)
- [eShop](http://quirm.net/wiki/eshop/) Has Affiliate,
- [Jigoshop](https://www.jigoshop.com/) Has Affiliate, Very Thorough Documentation, Very User Friendly, Is it to restrictive?
- WP Ecommerce - Horrible Reviews
- Woocommerce - good feedback
- [iSell](https://wp-ecommerce.net/wordpress-isell-easily-sell-digital-downloads-from-your-wordpress-site-1916) 2000 Downloads. Only supports digital sales and only works with PayPal but looks very promising!
- [Orbisius](https://wordpress.org/plugins/orbisius-cyberstore/) Similar to the one above paypal/digital
- [eStore](https://www.tipsandtricks-hq.com/wordpress-estore-plugin-complete-solution-to-sell-digital-products-from-your-wordpress-blog-securely-1059?ap_id=wpecommerce) More robust selling version
