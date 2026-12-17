# Puppeteer on AWS Lambda

[![Oxylabs promo code](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/Affiliate-Universal-1090x275.png)](https://oxylabs.io/pages/gitoxy?utm_source=github&utm_medium=referral&utm_content=puppeteer-on-aws-lambda&utm_campaign=banner&groupid=877)

<a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=puppeteer-on-aws-lambda&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/🚀_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
<a href="https://developers.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=puppeteer-on-aws-lambda&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📚_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
<a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=puppeteer-on-aws-lambda&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📊_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
<a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/💬_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
<a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/▶️_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>

- [What is Puppeteer on AWS Lambda?](#what-is-puppeteer-on-aws-lambda)
- [Problem #1 – Puppeteer is too big to push to Lambda](#problem-1--puppeteer-is-too-big-to-push-to-lambda)
- [Problem #2 – Puppeteer on AWS Lambda doesn't work](#problem-2--puppeteer-on-aws-lambda-doesnt-work)
- [Final note](#final-note)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contacts](#contacts)

## What is Puppeteer on AWS Lambda?

Puppeteer drives a headless Chromium instance from Node.js. AWS Lambda runs short-lived functions in a stripped-down Linux sandbox with hard limits on package size, memory and execution time. Putting the two together is attractive — browser automation that scales to zero and costs nothing when idle — and it fails in two predictable ways.

The first is size. The default `puppeteer` package downloads its own Chromium build, which is far larger than the 50 MB Lambda accepts on a direct upload. The second is the runtime: a stock Lambda image is missing the shared libraries Chromium links against, so the browser never starts.

Both have the same shape of fix — ship the function through S3, and use a Chromium build packaged for Lambda together with `puppeteer-core`. This repository covers the deployment script, the launch options and the memory setting that makes the function reliable in practice.

## Problem #1 – Puppeteer is too big to push to Lambda

AWS Lambda has a 50 MB limit on the zip file you push directly to it. Due to the fact that it installs Chromium, the Puppeteer package is significantly larger than that. However, this 50 MB limit doesn’t apply when you load the function from S3! See the documentation [here](https://docs.aws.amazon.com/lambda/latest/dg/gettingstarted-limits.html).

AWS Lambda quotas can be tight for Puppeteer:

![](https://images.prismic.io/oxylabs-sm/NDY2Y2NiY2ItY2Y5Yi00NDQ3LWEzMDAtNTM2MzQzM2U4M2Yw_depl-package.png?auto=compress,format&rect=0,0,934,200&w=934&h=200&fm=webp&q=75)

The 250 MB unzipped can be bypassed by uploading directly from an S3 bucket. So I create a bucket in S3, use a node script to upload to S3, and then update my Lambda code from that bucket. The script looks something like this:

```bash
"zip": "npm run build && 7z a -r function.zip ./dist/*  node_modules/",
"sendToLambda": "npm run zip && aws s3 cp function.zip s3://chrome-aws && rm function.zip && aws lambda update-function-code --function-name puppeteer-examples --s3-bucket chrome-aws --s3-key function.zip"
```

## Problem #2 – Puppeteer on AWS Lambda doesn’t work

By default, Linux (including AWS Lambda) doesn’t include the necessary libraries required to allow Puppeteer to function.

Fortunately, there already exists a package of Chromium built for AWS Lambda. You can find it [here](https://www.npmjs.com/package/chrome-aws-lambda). You will need to install it and puppeteer-core in your function that you are sending to Lambda. 

The regular Puppeteer package will not be needed and, in fact, counts against your 250 MB limit.

```node
npm i --save chrome-aws-lambda puppeteer-core
```

And then, when you are setting it up to launch a browser from Puppeteer, it will look like this:

```javascript
const browser = await chromium.puppeteer
        .launch({
            args: chromium.args,
            defaultViewport: chromium.defaultViewport,
            executablePath: await chromium.executablePath,
            headless: chromium.headless
        });
```

## Final note

Puppeteer requires more memory than a regular script, so keep an eye on your max memory usage. When using Puppeteer, I recommend at least 512 MB on your AWS Lambda function.
Also, don’t forget to run `await browser.close()` at the end of your script. Otherwise, you may end up with your function running until timeout for no reason because the browser is still alive and waiting for commands.

## Practical use cases

| Use case | What it shows |
| --- | --- |
| Staying inside the package limits | Why the 50 MB direct-upload limit is hit, and what S3 changes |
| Deploying from S3 | The `zip` and `sendToLambda` npm scripts that build and update the function |
| Installing the right packages | `chrome-aws-lambda` with `puppeteer-core` instead of full `puppeteer` |
| Launching the browser | `chromium.args`, `defaultViewport`, `executablePath` and `headless` |
| Sizing the function | Why 512 MB is a sensible floor for a Puppeteer Lambda |
| Shutting down cleanly | `await browser.close()`, so the function does not run to timeout |

## Why choose Oxylabs?

- **Access handled for you:** JavaScript rendering, proxy rotation and traffic challenges are the service's problem, not your code's.
- **Built for scale:** the same infrastructure behind millions of daily requests, with a 195+ country proxy pool underneath.
- **Output you can use:** Markdown, HTML, structured JSON or a screenshot, chosen per request.
- **Pay for results, not attempts:** you are charged for successfully delivered results — see [pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=puppeteer-on-aws-lambda&groupid=877).
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## FAQ

### Why can't I just `npm install puppeteer` for Lambda?

Because that package ships its own Chromium build and the result is far larger than the 50 MB Lambda accepts on a direct upload. `puppeteer-core` has the same API without the bundled browser, and a Lambda-specific Chromium package supplies the binary.

### Why does the browser fail to launch even after it deploys?

A stock Lambda image does not include the shared libraries Chromium needs. A Chromium build packaged for Lambda bundles them, which is what `chrome-aws-lambda` and its successors exist for.

### How much memory does the function need?

More than a plain script: 512 MB is a reasonable starting point, and heavy pages can want more. Lambda allocates CPU in proportion to memory, so raising it often shortens the run as well as preventing out-of-memory errors.

### Why does my function run until timeout?

Usually a browser left open. If `browser.close()` is skipped, or an error path returns before it, the process stays alive and the invocation only ends when the timeout does.

### Is there a way to avoid running browsers at all?

Yes — [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=puppeteer-on-aws-lambda&groupid=877) renders pages on its own infrastructure and returns HTML, JSON or a screenshot, so a Lambda that only needs the result can make one HTTP call and skip the browser entirely.

## Learn more

- [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=puppeteer-on-aws-lambda&groupid=877) — managed fetching, rendering and parsing, and its [documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=puppeteer-on-aws-lambda&groupid=877)
- [Puppeteer on AWS Lambda](https://oxylabs.io/blog/puppeteer-on-aws-lambda?utm_source=github&utm_medium=referral&utm_content=puppeteer-on-aws-lambda&groupid=877) — the full write-up
- [puppeteer-tutorial](https://github.com/oxylabs/puppeteer-tutorial) — Puppeteer from the beginning
- [puppeteer-proxy-integration-js](https://github.com/oxylabs/puppeteer-proxy-integration-js) — running Puppeteer through a proxy
- [Pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=puppeteer-on-aws-lambda&groupid=877)
- [Web scraping tutorials](https://github.com/oxylabs/web-scraping-tutorials) — the full index of Oxylabs tutorial repositories

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=puppeteer-on-aws-lambda&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.
