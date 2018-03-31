Welcome to the ubclaunchpad.github.io wiki!

## Deployment

Our website is auto-deployed from the master branch on [Netlify](https://app.netlify.com/sites/ubclaunchpad/overview). Currently I, Bruno Bachmann, administer the site. It is set to serve over HTTPS only, and therefore requires that all content it requests is served over HTTPS as well. The reason we're hosting on Netlify instead of Github Pages is because, unlike GitHub, Netlify can host on a custom domain (ubclaunchpad.com in our case) over HTTPS. It's important that the DNS A-record for ubclaunchpad.com points to the IP address of the Netlify server that is hosting ubclaunchpad.com. We do all our DNS administration through [G-Suite](https://gsuite.google.com/together/) (sign in to G-Suite the same way you sign in to GMail).