# Theme Options

Experience Builder provides the ability to update and configure many options in the USWDS SF Lightning Community template.

- [Theme Options](#theme-options)
  - [Colors](#colors)
  - [Images](#images)
  - [Fonts](#fonts)
  - [Component Drop Zones](#component-drop-zones)
    - [Shopping Cart](#shopping-cart)
    - [Announcement Banner](#announcement-banner)
    - [Footer Email Signup](#footer-email-signup)
  - [Theme Settings](#theme-settings)
    - [USA Banner Type](#usa-banner-type)
    - [Website/ Application Name](#website-application-name)
    - [Path to home page](#path-to-home-page)
    - [Logo Type](#logo-type)
    - [Header Secondary Nav Menu Name](#header-secondary-nav-menu-name)
    - [Custom Navigation Toggle](#custom-navigation-toggle)
    - [Display Login](#display-login)
    - [Custom User Profile Menu Toggle](#custom-user-profile-menu-toggle)
    - [Custom Search Toggle](#custom-search-toggle)
    - [Body Width](#body-width)
    - [Footer Settings](#footer-settings)
    - [Footer Navigation Menu Type](#footer-navigation-menu-type)
    - [Footer Main Nav Menu Name](#footer-main-nav-menu-name)
    - [Footer Secondary Nav Menu Name](#footer-secondary-nav-menu-name)
    - [Footer Social Nav Menu Name](#footer-social-nav-menu-name)
    - [Agency Name & Agency URL](#agency-name--agency-url)
    - [Contact Center Name](#contact-center-name)
    - [Contact Center Email](#contact-center-email)
    - [Contact Center Phone](#contact-center-phone)
    - [Contact Center URL & Contact Center Link Text](#contact-center-url--contact-center-link-text)
    - [Footer Region Toggle](#footer-region-toggle)
    - [Identifier Type](#identifier-type)
    - [Site Domain](#site-domain)
    - [Second Agency Name](#second-agency-name)
    - [Second Agency URL](#second-agency-url)
    - [Second Agency Logo Asset Name](#second-agency-logo-asset-name)
    - [Search Component](#search-component)
    - [Global Search Box](#global-search-box)
    - [User Profile Component](#user-profile-component)
    - [User Profile Menu](#user-profile-menu)
    - [Navigation Component](#navigation-component)

## Colors

The theme ships with a GSA-specific branding set. Rather than modifying the existing branding set, it is suggested that organizations create a new branding set and apply it to the theme.

## Images

By and large, a logo with a transparent background is best. However, due to the heavy contrast between the header (white) and identifier (black), it may be necessary to upload an image with a white background.

![header logo](img/header_logo.png)
![footer logo](img/footer_logo.png)

## Fonts

Source Sans Pro is the default font across the theme.

## Component Drop Zones

### Shopping Cart

![shopping cart zone](img/shopping_cart.png)

### Announcement Banner

### Footer Email Signup

This drop zone can be toggled on via the [Footer Region Toggle](#footer-region-toggle)

![footer email signup zone](img/footer_drop_zone.png)

## Theme Settings

In Experience Builder, the following fields are presented as configurable options in the Theme Settings menu. In many cases, turning a toggle on/off will hide or show a component drop zone on the page.

### USA Banner Type

![banner](img/banner.png)

US Government website banner to provide verifiable information to users. Four options available depending on the type of site.

- Options
  - Gov English (default)
  - Gov Spanish
  - Mil English
  - Mil Spanish

### Website/ Application Name

![website application name](img/website_name.png)

### Path to home page

/s

### Logo Type

Most government agency logos have a 1:1 aspect ratio. However, there are agencies or initiatives which produce rectangular logos where the name is included. In that case, the "Website/ Application Name" does not need to be displayed and should be hidden. For example:

![login.gov logo](img/login-gov-logo.svg)

**Note**, review [Images](#images) guidance for specifics about background colors and aspect ratios.

- Options
  - Square (default)
  - Wide

### Header Secondary Nav Menu Name

![secondary navigation menu](img/secondary_nav.png)

### Custom Navigation Toggle

![header navigation menu](img/header_nav.png)
Allows site manager to use out of the box Salesforce navigation menu styles (off) or override it (on) and use a USWDS-themed navigation bar.

- Options
  - On
  - Off

### Display Login

![login](img/login.png)
Hides or shows user profile menu component. Does not enable/disable login on the site. For instance, mysite.gov/s/login will still render. If removing the user profile menu component, it is suggested that the login page be updated.

- Options
  - Yes
  - No

### Custom User Profile Menu Toggle

![login](img/login.png)
Provides the ability to drop a custom User Profile Menu component in the place of the current menu.

- Options
  - On
  - Off

### Custom Search Toggle

![search](img/search.png)

If you choose not to display search on your site (you should), toggling the Custom Search to "On" and then not dropping a component into the drop zone will effectively hide the search box from your users. It will not prevent folks from going to /search though.

- Options
  - On
  - Off

### Body Width

![body](img/body.png)
All body widths scale for smaller devices.

- Options
  - Full (100% page width)
  - [Default] Standard (960px same as nav bar)
  - Wide (1336px)

### Footer Settings

### Footer Navigation Menu Type

![footer navigation menu](img/footer_nav.png)

- Options
  - [Default] Big, a menu with top level items and sub-menu items
  - Small, a flat menu structure without sub-menu items

### Footer Main Nav Menu Name

If you are having trouble finding the Navigation Menu Name or ID, run the following query:
`SELECT Id, DeveloperName, MasterLabel FROM NavigationLinkSet`

### Footer Secondary Nav Menu Name

![footer secondary menu](img/footer_secondary_nav.png)

### Footer Social Nav Menu Name

![footer social media menu](img/footer_social_media.png)

### Agency Name & Agency URL

![footer agency name and URL](img/footer_agency_name.png)

### Contact Center Name

![footer contact center name](img/footer_contact_center_name.png)

### Contact Center Email

![footer contact center email](img/footer_contact_email.png)

### Contact Center Phone

![footer contact center phone](img/footer_contact_phone.png)

### Contact Center URL & Contact Center Link Text

![footer contact center web link](img/footer_contact_link.png)

### Footer Region Toggle

Turning on the Footer Region Toggle opens up space on the left side of the footer where a component can be placed. **Note** the due to the background color of the footer, the outlining of the zone may be difficult to identify. The image below used a CSS override to make it more obvious.

![footer email signup zone](img/footer_drop_zone.png)

### Identifier Type

![footer identifier](img/footer_identifier.png)

Implementation of <https://designsystem.digital.gov/components/identifier/>
Default: English
Options:

- English
- Spanish
- Multi w Logo English
- Multi w Logo Spanish
- No Logo English
- No Logo Spanish
- Taxpayer Disclaimer English
- Taxpayer Disclaimer Spanish

### Site Domain

URL for the given community.

![footer site domain](img/footer_site_domain.png)

### Second Agency Name

If choosing a 'Multi' option from Identifier Type, enter name of the second agency which should be displayed.

### Second Agency URL

If choosing a 'Multi' option from Identifier Type, enter primary website of second agency.

### Second Agency Logo Asset Name

If choosing a 'Multi' option from Identifier Type, enter API name of ContentAsset.

- Once deployed, go to Files in the Salesforce app picker
- Select Libraries from left hand pane
- Upload new image under Asset Library folder
- Copy the API Name of the file
- Check "Let guest users see this asset file on public and login pages"
- Save
- Open Experience Builder for your community
- In the attributes menu, paste in the image API Name

### Search Component

### Global Search Box

### User Profile Component

### User Profile Menu

### Navigation Component
