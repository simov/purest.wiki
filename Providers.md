
## 100+ Supported Providers

1. Search for your provider in the list below<br>

  > Each provider's header is a link to that provider's official developer website

2. In case your provider is missing, you should either:
  - [Define new provider][create-new-provider] and add it to your instance manually
  - Define it in the [config/providers.json][purest-providers] file, and submit a PR about it

3. In case some path alias is missing, or if you don't like the pre-defined name, or you want to add specific options for an endpoint:
  - [Extend the provider][extend-existing-provider] with your own configuration
  - If you think your configuration is worth sharing with the others, add it to the [config/providers.json][purest-providers] file and submit a PR about it


---


#### [23andme](https://api.23andme.com)
Domain | Path | API
:--- | :--- | :---
`https://api.23andme.com` | *`[version]/{endpoint}`*<br><br>*`{endpoint}`*<br><br> | __default<br><br>oauth<br><br>
#### [500px](http://developers.500px.com)
Domain | Path | API
:--- | :--- | :---
`https://api.500px.com` | *`[version]/{endpoint}`*<br><br> | __default<br><br>
#### [aboutme](http://about.me/developer/api/docs/)
Domain | Path | API
:--- | :--- | :---
`https://api.about.me` | *`api/[version]/json/{endpoint}`*<br><br>*`api/[version]/json/user/{endpoint}`*<br><br>*`api/[version]/json/users/{endpoint}`*<br><br>*`api/[version]/json/services/{endpoint}`*<br><br> | __default<br><br>user<br><br>users<br><br>services<br><br>
#### [acton](https://developer.act-on.com)
Domain | Path | API
:--- | :--- | :---
`https://restapi.actonsoftware.com` | *`api/[version]/{endpoint}`*<br><br>*`{endpoint}`*<br><br> | __default<br><br>oauth<br><br>
#### [amazon](http://login.amazon.com/documentation)
Domain | Path | API
:--- | :--- | :---
`https://api.amazon.com` | *`{endpoint}`*<br><br>*`auth/o2/{endpoint}`*<br><br> | __default<br><br>oauth<br><br>
#### [angellist](https://angel.co/api)
Domain | Path | API
:--- | :--- | :---
`https://api.angel.co` | *`[version]/{endpoint}`*<br><br> | __default<br><br>
#### [appnet](https://developers.app.net)
Domain | Path | API
:--- | :--- | :---
`https://api.app.net` | *`{endpoint}`*<br><br> | __default<br><br>
#### [asana](https://asana.com/developers)
Domain | Path | API
:--- | :--- | :---
`https://app.asana.com` | *`api/[version]/{endpoint}`*<br><br>*`-/oauth_{endpoint}`*<br><br> | __default<br><br>oauth<br><br>
#### [assembla](http://api-doc.assembla.com)
Domain | Path | API
:--- | :--- | :---
`https://api.assembla.com` | *`[version]/{endpoint}.[type]`*<br><br>*`{endpoint}`*<br><br> | __default<br><br>oauth<br><br>
#### [basecamp](https://github.com/basecamp/bcx-api)
Domain | Path | API
:--- | :--- | :---
`https://basecamp.com` | *`[subpath]/api/[version]/{endpoint}.[type]`*<br><br> | __default<br><br>
`https://launchpad.37signals.com` | *`{endpoint}.[type]`*<br><br>*`authorization/{endpoint}`*<br><br> | id<br><br>oauth<br><br>
#### [beatport](https://oauth-api.beatport.com)
Domain | Path | API
:--- | :--- | :---
`https://oauth-api.beatport.com` | *`catalog/[version]/{endpoint}`*<br><br>*`identity/[version]/{endpoint}`*<br><br> | __default<br><br>oauth<br><br>
#### [beatsmusic](https://developer.beatsmusic.com)
Domain | Path | API
:--- | :--- | :---
`https://partner.api.beatsmusic.com` | *`[version]/api/{endpoint}`*<br><br>*`[version]/oauth2/{endpoint}`*<br><br> | __default<br><br>oauth<br><br>
#### [bitly](http://dev.bitly.com)
Domain | Path | API
:--- | :--- | :---
`https://api-ssl.bitly.com` | *`[version]/{endpoint}`*<br><br> | __default<br><br>
#### [bitbucket](https://confluence.atlassian.com/display/BITBUCKET)
Domain | Path | API
:--- | :--- | :---
`https://api.bitbucket.org` | *`[version]/{endpoint}`*<br><br> | __default<br><br>
#### [box](https://developers.box.com)
Domain | Path | API
:--- | :--- | :---
`https://api.box.com` | *`[version]/{endpoint}`*<br><br>*`oauth2/{endpoint}`*<br><br> | __default<br><br>oauth<br><br>
`https://upload.box.com` | *`api/[version]/{endpoint}`*<br><br> | upload<br><br>
`https://view-api.box.com` | *`[version]/{endpoint}`*<br><br> | view, view-api<br><br>
`https://upload.view-api.box.com` | *`[version]/{endpoint}`*<br><br> | view-upload<br><br>
`https://cloud.box.com` | *`shared/static/{endpoint}`*<br><br> | cloud, download<br><br>
#### [buffer](https://dev.buffer.com)
Domain | Path | API
:--- | :--- | :---
`https://api.bufferapp.com` | *`[version]/{endpoint}.[type]`*<br><br> | __default<br><br>
#### [campaignmonitor](https://www.campaignmonitor.com/api)
Domain | Path | API
:--- | :--- | :---
`https://api.createsend.com` | *`api/[version]/{endpoint}.[type]`*<br><br>*`oauth/{endpoint}`*<br><br> | __default<br><br>oauth<br><br>
#### [cheddar](https://cheddarapp.com/developer)
Domain | Path | API
:--- | :--- | :---
`https://api.cheddarapp.com` | *`[version]/{endpoint}`*<br><br> | __default<br><br>
#### [coderbits](https://coderbits.com/api)
Domain | Path | API
:--- | :--- | :---
`https://coderbits.com` | *`{endpoint}.[type]`*<br><br> | __default<br><br>
#### [coinbase](https://developers.coinbase.com)
Domain | Path | API
:--- | :--- | :---
`https://api.coinbase.com` | *`[version]/{endpoint}`*<br><br> | __default<br><br>
`https://www.coinbase.com` | *`oauth/{endpoint}`*<br><br> | oauth<br><br>
#### [constantcontact](https://developer.constantcontact.com)
Domain | Path | API
:--- | :--- | :---
`https://api.constantcontact.com` | *`[version]/{endpoint}`*<br><br> | __default<br><br>
#### [copy](https://developers.copy.com)
Domain | Path | API
:--- | :--- | :---
`https://api.copy.com` | *`rest/{endpoint}`*<br><br> | __default<br><br>
#### [coursera](https://tech.coursera.org)
Domain | Path | API
:--- | :--- | :---
`https://api.coursera.org` | *`api/{endpoint}.[version]`*<br><br> | __default<br><br>
#### [dailymile](http://www.dailymile.com/api/documentation)
Domain | Path | API
:--- | :--- | :---
`https://api.dailymile.com` | *`{endpoint}.[type]`*<br><br> | __default<br><br>
#### [dailymotion](https://developer.dailymotion.com)
Domain | Path | API
:--- | :--- | :---
`https://api.dailymotion.com` | *`{endpoint}`*<br><br>*`oauth/{endpoint}`*<br><br> | __default<br><br>oauth<br><br>
#### [deezer](http://developers.deezer.com)
Domain | Path | API
:--- | :--- | :---
`http://api.deezer.com` | *`{endpoint}`*<br><br> | __default<br><br>
#### [delivery](https://developers.delivery.com)
Domain | Path | API
:--- | :--- | :---
`https://api.delivery.com` | *`{endpoint}`*<br><br>*`third_party/access_{endpoint}`*<br><br> | __default<br><br>oauth<br><br>
#### [deviantart](https://www.deviantart.com/developers/)
Domain | Path | API
:--- | :--- | :---
`https://www.deviantart.com` | *`api/[version]/oauth2/{endpoint}`*<br><br>*`oauth2/{endpoint}`*<br><br> | __default<br><br>oauth<br><br>
#### [digitalocean](https://developers.digitalocean.com)
Domain | Path | API
:--- | :--- | :---
`https://api.digitalocean.com` | *`[version]/{endpoint}`*<br><br> | __default<br><br>
`https://cloud.digitalocean.com` | *`[version]/oauth/{endpoint}`*<br><br> | oauth<br><br>
#### [discogs](http://www.discogs.com/developers)
Domain | Path | API
:--- | :--- | :---
`https://api.discogs.com` | *`{endpoint}`*<br><br>*`oauth/{endpoint}`*<br><br> | __default<br><br>oauth<br><br>
#### [disqus](https://disqus.com/api/docs)
Domain | Path | API
:--- | :--- | :---
`https://disqus.com` | *`api/[version]/{endpoint}.[type]`*<br><br>*`api/oauth/[version]/access_{endpoint}/`*<br><br> | __default<br><br>oauth<br><br>
#### [dribbble](http://developer.dribbble.com)
Domain | Path | API
:--- | :--- | :---
`https://api.dribbble.com` | *`[version]/{endpoint}`*<br><br> | __default<br><br>
#### [dropbox](https://www.dropbox.com/developers)
Domain | Path | API
:--- | :--- | :---
`https://api.dropbox.com` | *`[version]/{endpoint}`*<br><br> | __default<br><br>
`https://api-content.dropbox.com` | *`[version]/{endpoint}`*<br><br> | files, api-content<br><br>
#### [echosign](https://secure.echosign.com/public/docs/restapi/v3)
Domain | Path | API
:--- | :--- | :---
`https://api.echosign.com` | *`api/rest/[version]/{endpoint}`*<br><br> | __default<br><br>
`https://secure.echosign.com` | *`oauth/refresh`*<br><br> | oauth<br><br>
#### [edmodo](https://developers.edmodo.com)
Domain | Path | API
:--- | :--- | :---
`https://api.edmodo.com` | *`{endpoint}`*<br><br>*`oauth/{endpoint}`*<br><br> | __default<br><br>oauth<br><br>
#### [elance](https://www.elance.com/q/api2)
Domain | Path | API
:--- | :--- | :---
`https://api.elance.com` | *`api2/{endpoint}`*<br><br>*`api2/oauth/{endpoint}`*<br><br> | __default<br><br>oauth<br><br>
#### [etsy](https://www.etsy.com/developers)
Domain | Path | API
:--- | :--- | :---
`https://openapi.etsy.com` | *`[version]/{endpoint}`*<br><br> | __default<br><br>
#### [eventbrite](http://developer.eventbrite.com)
Domain | Path | API
:--- | :--- | :---
`https://www.eventbriteapi.com` | *`[version]/{endpoint}`*<br><br> | __default<br><br>
#### [everyplay](https://developers.everyplay.com)
Domain | Path | API
:--- | :--- | :---
`https://api.everyplay.com` | *`{endpoint}`*<br><br>*`oauth2/access_{endpoint}`*<br><br> | __default<br><br>oauth<br><br>
#### [eyeem](https://www.eyeem.com/developers)
Domain | Path | API
:--- | :--- | :---
`https://api.eyeem.com` | *`[version]/{endpoint}`*<br><br> | __default<br><br>
#### [facebook](https://developers.facebook.com)
Domain | Path | API
:--- | :--- | :---
`https://graph.facebook.com` | *`{endpoint}`*<br><br>*`oauth/access_{endpoint}`*<br><br> | __default<br><br>oauth<br><br>
#### [familysearch](https://familysearch.org/developers)
Domain | Path | API
:--- | :--- | :---
`https://[subdomain]familysearch.org` | *`platform/{endpoint}`*<br><br> | __default<br><br>
#### [feedly](https://developer.feedly.com)
Domain | Path | API
:--- | :--- | :---
`https://[subdomain].feedly.com` | *`[version]/{endpoint}`*<br><br>*`[version]/auth/{endpoint}`*<br><br> | __default<br><br>oauth<br><br>
#### [fitbit](http://dev.fitbit.com)
Domain | Path | API
:--- | :--- | :---
`https://api.fitbit.com` | *`[version]/{endpoint}.[type]`*<br><br> | __default<br><br>
#### [flattr](http://developers.flattr.net)
Domain | Path | API
:--- | :--- | :---
`https://api.flattr.com` | *`rest/[version]/{endpoint}`*<br><br> | __default<br><br>
#### [flickr](https://www.flickr.com/services)
Domain | Path | API
:--- | :--- | :---
`https://api.flickr.com` | *`services/rest/{endpoint}`*<br><br> | __default<br><br>
`https://up.flickr.com` | *`services/upload/{endpoint}`*<br><br>*`services/replace/{endpoint}`*<br><br> | upload<br><br>replace<br><br>
#### [flowdock](https://www.flowdock.com/api)
Domain | Path | API
:--- | :--- | :---
`https://api.flowdock.com` | *`[version]/{endpoint}`*<br><br>*`oauth/{endpoint}`*<br><br> | __default<br><br>oauth<br><br>
`https://stream.flowdock.com` | *`{endpoint}`*<br><br> | stream<br><br>
#### [foursquare](https://developer.foursquare.com)
Domain | Path | API
:--- | :--- | :---
`https://api.foursquare.com` | *`[version]/{endpoint}`*<br><br> | __default<br><br>
#### [freshbooks](https://www.freshbooks.com/developers)
Domain | Path | API
:--- | :--- | :---
`https://[subdomain].freshbooks.com` | *`api/[version]/xml-in`*<br><br> | __default<br><br>
#### [geeklist](http://hackers.geekli.st)
Domain | Path | API
:--- | :--- | :---
`http://api.geekli.st` | *`[version]/{endpoint}`*<br><br> | __default<br><br>
#### [getpocket](http://getpocket.com/developer)
Domain | Path | API
:--- | :--- | :---
`https://getpocket.com` | *`[version]/{endpoint}`*<br><br> | __default<br><br>
#### [github](https://developer.github.com)
Domain | Path | API
:--- | :--- | :---
`https://api.github.com` | *`{endpoint}`*<br><br> | __default<br><br>
#### [gitlab](http://doc.gitlab.com/ce/api)
Domain | Path | API
:--- | :--- | :---
`https://gitlab.com` | *`api/[version]/{endpoint}`*<br><br>*`oauth/{endpoint}`*<br><br> | __default<br><br>oauth<br><br>
#### [gitter](https://developer.gitter.im)
Domain | Path | API
:--- | :--- | :---
`https://api.gitter.im` | *`[version]/{endpoint}`*<br><br> | __default<br><br>
`https://stream.gitter.im` | *`[version]/{endpoint}`*<br><br> | stream<br><br>
#### [goodreads](https://www.goodreads.com/api)
Domain | Path | API
:--- | :--- | :---
`https://www.goodreads.com` | *`{endpoint}`*<br><br> | __default<br><br>
#### [google](https://developers.google.com)
Domain | Path | API
:--- | :--- | :---
`https://www.googleapis.com` | *`{endpoint}`*<br><br>*`calendar/[version]/{endpoint}`*<br><br>*`plus/[version]/{endpoint}`*<br><br>*`youtube/[version]/{endpoint}`*<br><br>*`drive/[version]/{endpoint}`*<br><br>*`gmail/[version]/{endpoint}`*<br><br>*`upload/drive/[version]/{endpoint}`*<br><br>*`upload/gmail/[version]/{endpoint}`*<br><br>*`freebase/[version]/{endpoint}`*<br><br>*`tasks/[version]/{endpoint}`*<br><br>*`urlshortener/[version]/{endpoint}`*<br><br>*`pagespeedonline/[version]/{endpoint}`*<br><br>*`youtube/analytics/[version]/{endpoint}`*<br><br> | __default<br><br>calendar<br><br>plus<br><br>youtube<br><br>drive<br><br>gmail<br><br>upload-drive, drive-upload<br><br>upload-gmail, gmail-upload<br><br>freebase<br><br>tasks<br><br>urlshortener<br><br>pagespeedonline, pagespeed<br><br>youtube/analytics<br><br>
`https://maps.googleapis.com` | *`maps/api/{endpoint}`*<br><br> | gmaps<br><br>
`https://www.google.com` | *`m8/feeds/{endpoint}`*<br><br> | contacts<br><br>
`https://accounts.google.com` | *`o/oauth2/{endpoint}`*<br><br> | oauth<br><br>
#### [hackpad](https://hackpad.com/Hackpad-API-fQD2DRz22Wf)
Domain | Path | API
:--- | :--- | :---
`https://hackpad.com` | *`api/[version]/{endpoint}`*<br><br> | __default<br><br>
#### [harvest](https://github.com/harvesthq/api)
Domain | Path | API
:--- | :--- | :---
`https://[subdomain].harvestapp.com` | *`{endpoint}`*<br><br> | __default<br><br>
`https://api.harvestapp.com` | *`oauth2/{endpoint}`*<br><br> | oauth<br><br>
#### [heroku](https://devcenter.heroku.com/categories/platform-api)
Domain | Path | API
:--- | :--- | :---
`https://api.heroku.com` | *`{endpoint}`*<br><br> | __default<br><br>
`https://id.heroku.com` | *`oauth/{endpoint}`*<br><br> | oauth<br><br>
#### [imgur](https://api.imgur.com)
Domain | Path | API
:--- | :--- | :---
`https://api.imgur.com` | *`[version]/{endpoint}.[type]`*<br><br>*`oauth2/{endpoint}`*<br><br> | __default<br><br>oauth<br><br>
#### [instagram](https://instagram.com/developer)
Domain | Path | API
:--- | :--- | :---
`https://api.instagram.com` | *`[version]/{endpoint}`*<br><br> | __default<br><br>
#### [jawbone](https://jawbone.com/up/developer)
Domain | Path | API
:--- | :--- | :---
`https://jawbone.com` | *`nudge/api/[version]/{endpoint}`*<br><br>*`auth/oauth2/{endpoint}`*<br><br> | __default<br><br>oauth<br><br>
#### [kakao](https://developers.kakao.com)
Domain | Path | API
:--- | :--- | :---
`https://kapi.kakao.com` | *`[version]/{endpoint}`*<br><br> | __default<br><br>
`https://kauth.kakao.com` | *`oauth/{endpoint}`*<br><br> | oauth<br><br>
#### [linkedin](https://developer.linkedin.com)
Domain | Path | API
:--- | :--- | :---
`https://api.linkedin.com` | *`[version]/{endpoint}`*<br><br> | __default<br><br>
#### [live](https://msdn.microsoft.com/en-us/library/dn783283.aspx)
Domain | Path | API
:--- | :--- | :---
`https://apis.live.net` | *`[version]/{endpoint}`*<br><br> | __default<br><br>
`https://login.live.com` | *`oauth20_{endpoint}.srf`*<br><br> | oauth<br><br>
#### [mailchimp](https://apidocs.mailchimp.com)
Domain | Path | API
:--- | :--- | :---
`https://[subdomain].api.mailchimp.com` | *`[version]/{endpoint}.[type]`*<br><br>*`export/[version]/{endpoint}`*<br><br> | __default<br><br>export<br><br>
`https://login.mailchimp.com` | *`oauth2/{endpoint}`*<br><br> | oauth<br><br>
#### [mailgun](http://documentation.mailgun.com/)
Domain | Path | API
:--- | :--- | :---
`https://api.mailgun.net` | *`[version]/{endpoint}`*<br><br> | __default<br><br>
#### [mapmyfitness](https://developer.underarmour.com)
Domain | Path | API
:--- | :--- | :---
`https://oauth2-api.mapmyapi.com` | *`[version]/{endpoint}`*<br><br>*`[version]/oauth2/uacf/access_{endpoint}`*<br><br> | __default<br><br>oauth<br><br>
#### [mandrill](https://mandrillapp.com/api/docs/)
Domain | Path | API
:--- | :--- | :---
`https://mandrillapp.com` | *`api/[version]/{endpoint}.[type]`*<br><br> | __default<br><br>
#### [meetup](http://www.meetup.com/meetup_api)
Domain | Path | API
:--- | :--- | :---
`https://api.meetup.com` | *`[version]/{endpoint}`*<br><br> | __default<br><br>
`https://secure.meetup.com` | *`oauth2/access`*<br><br> | oauth<br><br>
#### [mixcloud](https://www.mixcloud.com/developers)
Domain | Path | API
:--- | :--- | :---
`https://api.mixcloud.com` | *`{endpoint}`*<br><br> | __default<br><br>
#### [moves](https://dev.moves-app.com)
Domain | Path | API
:--- | :--- | :---
`https://api.moves-app.com` | *`api/[version]/{endpoint}`*<br><br>*`oauth/[version]/access_{endpoint}`*<br><br> | __default<br><br>oauth<br><br>
#### [odesk](https://developers.odesk.com)
Domain | Path | API
:--- | :--- | :---
`https://www.odesk.com` | *`api/{endpoint}.[type]`*<br><br>*`api/auth/[version]/{endpoint}.[type]`*<br><br>*`api/profiles/[version]/{endpoint}.[type]`*<br><br>*`api/hr/[version]/{endpoint}.[type]`*<br><br> | __default<br><br>auth<br><br>profiles<br><br>hr<br><br>
#### [openstreetmap](http://wiki.openstreetmap.org/wiki/API_v0.6)
Domain | Path | API
:--- | :--- | :---
`http://api.openstreetmap.org` | *`api/[version]/{endpoint}`*<br><br> | __default<br><br>
#### [organisedminds](http://organisedminds.com/support/api)
Domain | Path | API
:--- | :--- | :---
`https://app.organisedminds.com` | *`api/{endpoint}`*<br><br>*`oauth/{endpoint}`*<br><br> | __default<br><br>oauth<br><br>
#### [paypal](https://developer.paypal.com)
Domain | Path | API
:--- | :--- | :---
`https://api.paypal.com` | *`[version]/payments/{endpoint}`*<br><br>*`[version]/vault/{endpoint}`*<br><br>*`[version]/identity/openidconnect/{endpoint}`*<br><br>*`[version]/identity/openidconnect/{endpoint}service`*<br><br>*`[version]/invoicing/{endpoint}`*<br><br>*`[version]/payment-experience/{endpoint}`*<br><br>*`[version]/notifications/{endpoint}`*<br><br> | payments<br><br>vault<br><br>identity<br><br>oauth<br><br>invoicing<br><br>payment-experience<br><br>notifications<br><br>
#### [pipelinedeals](https://www.pipelinedeals.com/api/docs/introduction)
Domain | Path | API
:--- | :--- | :---
`https://api.pipelinedeals.com` | *`api/[version]/{endpoint}.[type]`*<br><br> | __default<br><br>
#### [plurk](http://www.plurk.com/API)
Domain | Path | API
:--- | :--- | :---
`http://www.plurk.com` | *`APP/{endpoint}`*<br><br> | __default<br><br>
#### [podio](https://developers.podio.com)
Domain | Path | API
:--- | :--- | :---
`https://api.podio.com` | *`{endpoint}`*<br><br> | __default<br><br>
`https://podio.com` | *`oauth/{endpoint}`*<br><br> | oauth<br><br>
#### [rdio](http://www.rdio.com/developers)
Domain | Path | API
:--- | :--- | :---
`https://services.rdio.com` | *`api/[version]/{endpoint}`*<br><br>*`oauth2/{endpoint}`*<br><br> | __default<br><br>oauth<br><br>
#### [redbooth](https://redbooth.com/api)
Domain | Path | API
:--- | :--- | :---
`https://redbooth.com` | *`api/[version]/{endpoint}`*<br><br>*`oauth2/{endpoint}`*<br><br> | __default<br><br>oauth<br><br>
#### [reddit](http://www.reddit.com/dev/api)
Domain | Path | API
:--- | :--- | :---
`https://api.reddit.com` | *`{endpoint}`*<br><br> | __default<br><br>
`https://oauth.reddit.com` | *`api/[version]/{endpoint}`*<br><br> | auth<br><br>
`https://ssl.reddit.com` | *`api/[version]/access_{endpoint}`*<br><br> | oauth<br><br>
#### [rubygems](http://guides.rubygems.org/rubygems-org-api)
Domain | Path | API
:--- | :--- | :---
`https://rubygems.org` | *`api/[version]/{endpoint}.[type]`*<br><br> | __default<br><br>
#### [runkeeper](http://developer.runkeeper.com)
Domain | Path | API
:--- | :--- | :---
`https://api.runkeeper.com` | *`{endpoint}`*<br><br> | __default<br><br>
#### [salesforce](https://developer.salesforce.com)
Domain | Path | API
:--- | :--- | :---
`https://[subdomain].salesforce.com` | *`{endpoint}`*<br><br>*`services/data/[version]/{endpoint}`*<br><br> | __default<br><br>services<br><br>
`https://login.salesforce.com` | *`services/oauth2/{endpoint}`*<br><br> | oauth<br><br>
#### [sendgrid](http://sendgrid.com/docs/)
Domain | Path | API
:--- | :--- | :---
`https://api.sendgrid.com` | *`api/{endpoint}.[type]`*<br><br> | __default<br><br>
#### [shoeboxed](https://github.com/Shoeboxed/api)
Domain | Path | API
:--- | :--- | :---
`https://api.shoeboxed.com` | *`[version]/{endpoint}`*<br><br> | __default<br><br>
`https://id.shoeboxed.com` | *`oauth/{endpoint}`*<br><br> | oauth<br><br>
#### [shopify](https://docs.shopify.com/api)
Domain | Path | API
:--- | :--- | :---
`https://[subdomain].myshopify.com` | *`{endpoint}.[type]`*<br><br> | __default<br><br>
#### [skyrock](http://www.skyrock.com/developer)
Domain | Path | API
:--- | :--- | :---
`https://api.skyrock.com` | *`[version]/{endpoint}.[type]`*<br><br> | __default<br><br>
#### [slack](https://api.slack.com)
Domain | Path | API
:--- | :--- | :---
`https://slack.com` | *`api/{endpoint}`*<br><br> | __default<br><br>
#### [slice](https://developer.slice.com)
Domain | Path | API
:--- | :--- | :---
`https://api.slice.com` | *`api/[version]/{endpoint}`*<br><br>*`oauth/{endpoint}`*<br><br> | __default<br><br>oauth<br><br>
#### [socrata](http://dev.socrata.com)
Domain | Path | API
:--- | :--- | :---
`https://[subdomain]` | *`api/{endpoint}.[type]`*<br><br> | __default<br><br>
#### [soundcloud](https://developers.soundcloud.com)
Domain | Path | API
:--- | :--- | :---
`https://api.soundcloud.com` | *`{endpoint}.[type]`*<br><br>*`oauth2/{endpoint}`*<br><br> | __default<br><br>oauth<br><br>
#### [spotify](https://developer.spotify.com)
Domain | Path | API
:--- | :--- | :---
`https://api.spotify.com` | *`[version]/{endpoint}`*<br><br> | __default<br><br>
`https://accounts.spotify.com` | *`api/{endpoint}`*<br><br> | oauth<br><br>
#### [square](https://connect.squareup.com)
Domain | Path | API
:--- | :--- | :---
`https://connect.squareup.com` | *`[version]/{endpoint}`*<br><br> | __default<br><br>
#### [stackexchange](https://api.stackexchange.com)
Domain | Path | API
:--- | :--- | :---
`https://api.stackexchange.com` | *`[version]/{endpoint}`*<br><br> | __default<br><br>
#### [stocktwits](http://stocktwits.com/developers)
Domain | Path | API
:--- | :--- | :---
`https://api.stocktwits.com` | *`api/[version]/{endpoint}.[type]`*<br><br> | __default<br><br>
#### [stormz](http://developer.stormz.me)
Domain | Path | API
:--- | :--- | :---
`https://api.stormz.me` | *`[version]/{endpoint}`*<br><br> | __default<br><br>
#### [strava](http://strava.github.io/api)
Domain | Path | API
:--- | :--- | :---
`https://www.strava.com` | *`api/[version]/{endpoint}`*<br><br> | __default<br><br>
#### [stripe](https://stripe.com/docs)
Domain | Path | API
:--- | :--- | :---
`https://api.stripe.com` | *`[version]/{endpoint}`*<br><br> | __default<br><br>
`https://connect.stripe.com` | *`oauth/{endpoint}`*<br><br> | oauth<br><br>
#### [surveygizmo](http://apihelp.surveygizmo.com)
Domain | Path | API
:--- | :--- | :---
`https://restapi.surveygizmo.com` | *`[version]/{endpoint}`*<br><br> | __default<br><br>
#### [surveymonkey](https://developer.surveymonkey.com)
Domain | Path | API
:--- | :--- | :---
`https://api.surveymonkey.net` | *`[version]/{endpoint}`*<br><br> | __default<br><br>
#### [thingiverse](http://www.thingiverse.com/developers)
Domain | Path | API
:--- | :--- | :---
`https://api.thingiverse.com` | *`{endpoint}`*<br><br> | __default<br><br>
#### [trakt](http://docs.trakt.apiary.io)
Domain | Path | API
:--- | :--- | :---
`https://api-v2launch.trakt.tv` | *`{endpoint}`*<br><br>*`oauth/{endpoint}`*<br><br> | __default<br><br>oauth<br><br>
#### [traxo](https://developer.traxo.com)
Domain | Path | API
:--- | :--- | :---
`https://api.traxo.com` | *`[version]/{endpoint}`*<br><br> | __default<br><br>
`https://www.traxo.com` | *`oauth/{endpoint}`*<br><br> | oauth<br><br>
#### [trello](https://trello.com/docs)
Domain | Path | API
:--- | :--- | :---
`https://api.trello.com` | *`[version]/{endpoint}`*<br><br> | __default<br><br>
#### [tripit](https://www.tripit.com/developer)
Domain | Path | API
:--- | :--- | :---
`https://api.tripit.com` | *`[version]/{endpoint}`*<br><br> | __default<br><br>
#### [tumblr](https://www.tumblr.com/docs/en/api/v2)
Domain | Path | API
:--- | :--- | :---
`http://api.tumblr.com` | *`[version]/{endpoint}`*<br><br> | __default<br><br>
#### [twitch](http://dev.twitch.tv)
Domain | Path | API
:--- | :--- | :---
`https://api.twitch.tv` | *`kraken/{endpoint}`*<br><br>*`kraken/oauth2/{endpoint}`*<br><br> | __default<br><br>oauth<br><br>
#### [twitter](https://dev.twitter.com)
Domain | Path | API
:--- | :--- | :---
`https://api.twitter.com` | *`[version]/{endpoint}.[type]`*<br><br>*`oauth2/{endpoint}`*<br><br> | __default<br><br>oauth<br><br>
#### [uber](https://developer.uber.com)
Domain | Path | API
:--- | :--- | :---
`https://[subdomain].uber.com` | *`[version]/{endpoint}`*<br><br> | __default<br><br>
`https://login.uber.com` | *`oauth/{endpoint}`*<br><br> | oauth<br><br>
#### [underarmour](https://developer.underarmour.com)
Domain | Path | API
:--- | :--- | :---
`https://api.ua.com` | *`[version]/{endpoint}`*<br><br>*`[version]/oauth2/uacf/access_{endpoint}`*<br><br> | __default<br><br>oauth<br><br>
#### [upwork](https://developers.upwork.com)
Domain | Path | API
:--- | :--- | :---
`https://www.upwork.com` | *`api/{endpoint}.[type]`*<br><br>*`api/auth/[version]/{endpoint}.[type]`*<br><br>*`api/profiles/[version]/{endpoint}.[type]`*<br><br>*`api/hr/[version]/{endpoint}.[type]`*<br><br> | __default<br><br>auth<br><br>profiles<br><br>hr<br><br>
#### [uservoice](https://developer.uservoice.com)
Domain | Path | API
:--- | :--- | :---
`https://[subdomain].uservoice.com` | *`api/[version]/{endpoint}.[type]`*<br><br> | __default<br><br>
#### [vend](https://developers.vendhq.com)
Domain | Path | API
:--- | :--- | :---
`https://[subdomain].vendhq.com` | *`api/{endpoint}`*<br><br>*`api/1.0/{endpoint}`*<br><br> | __default<br><br>oauth<br><br>
#### [vimeo](https://developer.vimeo.com)
Domain | Path | API
:--- | :--- | :---
`https://api.vimeo.com` | *`{endpoint}`*<br><br> | __default<br><br>
#### [vk](http://vk.com/dev)
Domain | Path | API
:--- | :--- | :---
`https://api.vk.com` | *`method/{endpoint}`*<br><br> | __default<br><br>
#### [weibo](http://open.weibo.com)
Domain | Path | API
:--- | :--- | :---
`https://api.weibo.com` | *`[version]/{endpoint}.[type]`*<br><br> | __default<br><br>
#### [wikimapia](http://wikimapia.org/api)
Domain | Path | API
:--- | :--- | :---
`http://api.wikimapia.org` | *`{endpoint}`*<br><br> | __default<br><br>
#### [withings](http://oauth.withings.com/api)
Domain | Path | API
:--- | :--- | :---
`https://wbsapi.withings.net` | *`[version]/{endpoint}`*<br><br> | __default<br><br>
#### [wordpress](https://developer.wordpress.com)
Domain | Path | API
:--- | :--- | :---
`https://public-api.wordpress.com` | *`rest/[version]/{endpoint}`*<br><br> | __default<br><br>
#### [xing](https://dev.xing.com)
Domain | Path | API
:--- | :--- | :---
`https://api.xing.com` | *`[version]/{endpoint}.[type]`*<br><br> | __default<br><br>
#### [yahoo](https://developer.yahoo.com)
Domain | Path | API
:--- | :--- | :---
`https://social.yahooapis.com` | *`[version]/{endpoint}`*<br><br> | social<br><br>
`https://query.yahooapis.com` | *`[version]/{endpoint}`*<br><br> | query, yql<br><br>
`http://where.yahooapis.com` | *`[version]/{endpoint}`*<br><br> | where, geo<br><br>
`https://api.login.yahoo.com` | *`oauth/[version]/get_{endpoint}`*<br><br> | oauth<br><br>
#### [yammer](https://developer.yammer.com)
Domain | Path | API
:--- | :--- | :---
`https://www.yammer.com` | *`api/[version]/{endpoint}.[type]`*<br><br> | __default<br><br>
#### [yandex](https://tech.yandex.com)
Domain | Path | API
:--- | :--- | :---
`https://login.yandex.ru` | *`{endpoint}`*<br><br> | login<br><br>
#### [zendesk](https://developer.zendesk.com)
Domain | Path | API
:--- | :--- | :---
`https://[subdomain].zendesk.com` | *`api/[version]/{endpoint}.[type]`*<br><br> | __default<br><br>


  [purest-providers]: https://github.com/simov/purest/blob/master/config/providers.json
  [create-new-provider]: https://github.com/simov/purest#create-new-provider
  [extend-existing-provider]: https://github.com/simov/purest#extend-existing-provider
