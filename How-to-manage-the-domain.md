The website is published with [Github Pages](https://pages.github.com/) and is accessible at the [imanlab.github.io](https://imanlab.github.io) domain by default, but it can be set up to be accessible via a custom domain as well, such as [intmanlab.com](https://intmanlab.com). In order to do so some settings have to be specified both on GitHub's side and on the domain registrar's side.

# Registrar settings

The registrar is the company you buy the domain from. The most known are [Godaddy](https://godaddy.com), [Namecheap](https://namecheap.com) and [Domain.com](https://domain.com), but there are many others and they all offer similar services. This guide is based on Godaddy's website, but it should be easy to follow the instructions for any registrar. 

Obviously to use a custom domain you first have to own it: this is not covered here, but should be quite straightforward.

Once you own a domain, find it in you [domain list](https://dcc.godaddy.com/domains), click on it (or on a "manage domain" link, depending on your registrar), find the section that says "[manage DNS](https://dcc.godaddy.com/manage/intmanlab.com/dns?plid=1)" and open it. You should see a list of DNS entries similar to this image:

[[/img/settings/DNS_settings_godaddy.png]]

**The values could be different: you need to make sure that they are in accordance with the GitHub guide [for apex domains](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site#configuring-an-apex-domain) and for [the `www` subdomain](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site#configuring-an-apex-domain-and-the-www-subdomain-variant).**

This might change in the future, but currently it means that the `A` records should point from `@` to GitHub's IP addresses and a `CNAME` record should point from `www` to `imanlab.github.io` or whatever the original domain is.

This will ensure that the custom domains point to the website served by GitHub.

Note: for GoDaddy you might want to double check that the "Forwarding settings" in the DNS page are completely disabled.

[[/img/settings/forwarding_settings_godaddy.png]]

# GitHub settings

Now we have to inform GitHub about the existance of the custom domain.

Doing so is really easy: just open the settings page of the repository and find the "Pages" tab.  
Direct link: [https://github.com/USER/RESPOSITORY/settings/pages](https://github.com/imanlab/imanlab.github.io/settings/pages).

Once there, you should check that:

 1. The custom domain is correctly specified in the "Custom domain" text box.
 2. Enforce HTTPS is checked.

[[/img/settings/github_pages_settings.png]]

If you see any errors or warning on this page and you have just changed any value on the registrar side, consider that such changes might take from 30 minutes up to 24 hours to correctly propagate everywhere, so you should wait one day and come back to this page. If the errors are still there then something is wrong and you should double check everything.

In a similar way, if you had an error and corrected it you might find that the website might still wait to display correctly. This might happen for two reasons:

1. Changes might take up to 24 hours to propagate, so check if the error still persists after that.
2. Devices such as smartphone or computers might cache information about DNS, certificates, domains and web pages, so even if the website and domain are serving the correct information the devices might still be using old, outdated or wrong information. To understand if this is the case you might try to get non-cached information by using Incognito/Private browsing or switching to another device that has not recently visited the website.