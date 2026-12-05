---
title: Web Scraping
tags: []
category: Computer
subcategory: Programming & Databases
publish: true
---
## Playwright

- 2024: Seems like this is now the best\... it's an automation testing tool\... but screen scraping is easy. AND, it can be run in headless mode (no UI, could run on AWS/Server) [Playwright WebSite](https://playwright.dev/python/)

## Puppeteer Setup

- what it is: headless chromium
- I did research in Dec 2019\... and this looked like the best one out there, very powerful, east to setup, great documentation, handles SPA and javascript
  - Alternatives: phantonmjs (no longer being actively developed)
- Install
      npm install puppeteer -g

  (requires node/npm to be installed) . -g installs it globally so it's available to all projects
- optional. install fs-extra that makes writing files locally easier
      npm install -g fs-extra
- create folder where you'll use your scripts
  - in the folder create a link to the globally installed puppeteer (without this you'll get module not found error)
        npm link puppeteer

## Puppeteer Articles and Examples

- [Sophisticated Script](https://antoinevastel.com/crawler/2018/09/17/simple-crawler-puppeteer.html) This opens a file of URLs and visits each of them. It does it synchronously.
- [Looks promising](https://antoinevastel.com/crawler/2018/09/20/parallel-crawler-puppeteer.html) This is the same author as above; but he spawns multiple browsers and pages; but controls how many are spawned
- [Good Overview](https://codeburst.io/a-guide-to-automating-scraping-the-web-with-javascript-chrome-puppeteer-node-js-b18efb9e9921) step by step of setting up Puppeteer and scraping fields from a pages

## Puppeteer Common Tasks

- take screenshot and save to temp.png: await page.screenshot({path: 'temp.png'});
- extract all the links

``\
` const stories = await page.evaluate(() => {`\
`     const links = Array.from(document.querySelectorAll('div.title > a'))`\
`     return links.map(link => link.href).slice(0, 10)`\
`  })`\
`  console.log(stories);`

- proxy: const browser = await puppeteer.launch({args: \[ '\--proxy-server=127.0.0.1:3030' \], headless:false});
- set header (to avoid being treated like a bot: await page.setExtraHTTPHeaders({Referer: '<https://sparktoro.com/>'})
- Enter data on site and click button

``\
`   await page.focus('#wpcf7-f97-p311-o1 > form > p:nth-child(4) > label > span > textarea')`\
`  await page.keyboard.type("Hello Aymen ! It is me your PuppeteerBot, i test your contact form !");`\
`  //Click on the submit button`\
`  await page.click('#wpcf7-f97-p311-o1 > form > p:nth-child(5) > input')  `\
` `

- Extract table data\.... This gets all the TableRows and returns them in an array: eg: row1,row2.. Changing selector to: table tr td\... returns each cell value as an entry in the array eg: cell1,cell2,cell3

``\
`      const data = await page.evaluate(() => {`\
`        const tds = Array.from(document.querySelectorAll('table tr'))`\
`        return tds.map(td => td.innerText)`\
`      });`\
` `

- Extract data: go to page in Chrome, right click: Inspect, Right-click\>copy selector
  - havent been able to get this to work
