Welcome to the https://pops.gq 's docs.

It is a free URL shortening service and API. I had one more [URL shortener](https://github.com/KrishGarg/url-shortner) but I created another one because the old one wasn't good in terms of OG tags and meta stuff and its backend was managed on serverless functions. I won't close/stop that one, but I won't manage it anymore.

I switched to [Deta](https://www.deta.sh/) because 1st of all, I could directly host an Express app with no issues and a managed, scalable, and unlimited storage database and everything for free.

Anyways, API docs [[this way|API Routes]].

And if you want to deploy your own copy of this for free, you will have to edit the domain name in the frontend in the index.js file. And I don't know but for some reason, when deployed like this, the favicon doesn't work.

[![Deploy](https://button.deta.dev/1/svg)](https://go.deta.dev/deploy?repo=https://github.com/KrishGarg/url-shortner-2)