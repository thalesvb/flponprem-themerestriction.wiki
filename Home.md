# Fiori Launchpad (ABAP) Theme Restriction

## How-to use this repo to apply restrictions

1. Install repository into your system (explained in abapGit docs)
1. Implement BAdI `ZFLP_THEME_RESTRICTION_SPOT` with your own logic (query "How to Implement a BAdI" either in SAP Help or your favorite search engine).
1. That's all

A simple example implementation is provided for reference, but shouldn't be really used as a copy/inheritance for the real deal. It restricts by user and allows only a few themes for that specific user.

![Launchpad settings displaying only a few themes after restriction](https://github.com/thalesvb/flponprem-themerestriction/wiki/img/themesel.png)