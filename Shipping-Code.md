- [Write an RFC](https://github.com/sanctuarycomputer/studio/wiki/Shipping-Code#write-an-rfc)
- Build a Zenhub Board
- Do Weekly Sprint Plans
- [Sanity.io Best Practices](https://github.com/sanctuarycomputer/studio/wiki/Shipping-Code#sanityio-best-practices)
- [Setup Automated Testing & Deployments](https://github.com/sanctuarycomputer/studio/wiki/Shipping-Code#setup-automated-testing--deployments)
- [Complete the Launch Checklist](https://github.com/sanctuarycomputer/studio/wiki/Shipping-Code#complete-the-launch-checklist)
- Handoff an Operator Manual
- Code Best Practices

## Write an RFC

Before we start a project, the first contributor and project lead is tasked with
writing an RFC.

A Request for Comments (RFC) is a short document made at the beginning of a new project, 
or perhaps before starting a complicated feature. It very briefly outlines how 
things will be executed, so the rest of the team can comment and offer suggestions.

An RFC is a version controlled markdown file that lives in the repo under the `rfcs`
folder. When the RFC draft is complete, it's submitted as a PR that the entire team
is expected to read over and ask questions / provide comments.

### Why?

- As a newer developer, it's normal to need help sometimes. Outlining the project at 
the beginning will help you identify places where you will need to collaborate with 
another developer or do some independent research. It will also help everyone plan.
- As a more experienced developer, a lot of your knowledge sits in the back of your 
mind. Jotting down the overall approach will help you remember to factor in steps 
that you might forget later, or identify areas in the project where your default 
approach could be improved, or where you'd like to try something new.
- The shared document promotes knowledge sharing within the team.
- Ticket estimation will be a breeze (& more accurate!)

### What goes in it?

The format is pretty open and can include whatever topics seem relevant. Here's
some ideas:

- Abstract (what is it about / what will it do / who will use it)
- Tech stack / Frameworks
- Libraries & other  Dependencies
- UI/UX
- Network interactions / API endpoints
- Hosting & Deployment
- Potential Challenges
- Other topics if they apply, like Metrics, Security or Performance considerations  

### Examples: 

- [Roti Delivery Functionality (adding a new feature to a complicated project)](https://github.com/sanctuarycomputer/roti/pull/1246)
- [Light Site (Frontend)](https://github.com/sanctuarycomputer/light-site/blob/20444e6779f0a20c38aebb56edee971131a09f27/rfcs/001_APPROACH.md)
- [Light API Onboarding (backend)](https://github.com/sanctuarycomputer/light-two/blob/0e79d6f8d127cbfca4337ec87a4aec5d98d8ddde/rfcs/LIGHTOS_ONBOARDING.md)

### More Reading:

- https://blog.pragmaticengineer.com/scaling-engineering-teams-via-writing-things-down-rfcs/

## Build a Zenhub Board

TODO

## Sanity.io Best Practices

Almost every project we work on will need a CMS. We've used just every one on the planet, and nowadays we're recommending Sanity.io. Why? It's powerful, lightning fast, reasonably priced, and has some great import tools.

However, with great power comes great responsibility. If you're not careful, it's possible to design a very slow, poorly performant set of queries that are really hard to untangle and fix. 

A couple high level notes:
- "Making JSON structures to send" (JSON serialization) is usually the slowest part of a backend server. Slim data is faster - this makes a noticeable difference.
- Sanity uses a powerful cache and CDN to return responses very quickly - this works great when you keep complexity low. We want to work with Sanity's cache as much as possible.

Here's some guidelines for making a _really_ fast Sanity.io app.

### Avoid joins in queries

GROQ makes it easy to "combine records" using the `->` operator. It's super handy - but probably the most dangerous part of GROQ. When used often, it will slow your queries to a crawl.

This query gets all `blogPost`s with a category who's slug is the word `react`, orders them in descending chronological order:
```js
// Avoid using the -> operator. Read more for other alternatives

const response = await Sanity.fetch(
  `*[
    _type == 'blogPost' 
    && category->slug == 'react'
  ] | order(_createdAt desc) {
    title,
    category->{slug},
    "authors": authors[]->{ name, slug },
  }`
);
```

The problem here is that in addition to our `blogPost`, we're also side-loading the `category` and all of the `authors`, and then we're creating _more_ objects to send over HTTP.

This is convenient! But it means whenever Sanity has to recreate this response, it needs to search through 3 different tables and organize all of that data into your custom shapes just to send it back!

**Instead, prefer more small, simple requests over big complicated ones.**

### Avoid using GROQ to reshape data for convenience

Sanity's GROQ query language allows you to take "raw" CMS data, and ask for it in specific shapes. Of course, that's rad. You can feed your data into React Components in exactly the most convenient shape you can think of.

However - when you "reshape" data, you're asking the Sanity servers to do more work.

This example shows a query that moves the `title` key inside an object called `"meta"`.
```js
// Avoid this:
const data = SanityClient.fetch(`*[type === 'blogPost']{
  "meta": {
    title: title
  }
});
```

However, this means that Sanity's backend has to loop over every single record, and add an enclosing object. That means a) the request is slower, because Sanity has to do that, and b) the data sent over HTTP is bigger.

**Instead, reshape data on the client side.**
```js
// Do this instead:
const rawData = await SanityClient.fetch(`*[type === 'blogPost']{ 
  title 
}`);
const data = rawData.map(blogPost => {
  return {
    meta: { title: blogPost.title }
  }
});
```

### Prefer getDocument & stash Sanity documents in Redux

The fastest way to get a document from Sanity (when you know it's ID) is to use `SanityClient.getDocument` or `SanityClient.getDocuments`. When you use that, you know you're getting all the data in each document. 

So! **Keep full documents in redux so you only need to ask for it once.**
```js
// Redux Action
const fetchSanityDocumentByID = (id) => {
  return (dispatch, getState) => {
    const existingDocument = getState().sanityDocuments[id];
    return dispatch({
      type: 'FETCH_SANITY_DOCUMENT_BY_ID',
      payload: existingDocument 
        ? Promise.resolve(existingDocument)
        : SanityClient.getDocument(id)
    });
  }
}

// sanityDocuments Reducer
export default (state, action) => {
  switch (action.type) {
    case 'FETCH_SANITY_DOCUMENT_BY_ID_FULFILLED':
      const newState = { ...state };
      newState[action.payload._id] = action.payload;
      return action.payload;
    default:
      return state;
  }
};
```

**Take steps to ensure you're only every loading something from Sanity once.**

### Load your "Main Doc" then "Dependencies" in two steps

Ok - so we should avoid using the `->` operator. In that case, how do I load my relationship data?

Well - you should think in terms of "main doc" > "dependencies".

This query loads an author with the slug `sohee-lim`, and then includes all of Sohee's articles, and her editor in the same JSON.
```js
const author = await Sanity.fetch(
  `*[_type == 'author' && slug == 'sohee-lim'][0] {
    "editor"->editor{...},
    "articles"->articles[]{...}
  }`
);
```

This is slow, and hard for Sanity to cache (if any articles change, this payload breaks).

Instead, do something like this (`ContainerBase` works great for this):
```js
// Load the main document
const author = await Sanity.fetch(
  `*[_type == 'author' && slug == 'sohee-lim'][0]`
);
// Load all dependencies (but remember to check redux first!)
const [editor, ...articles] = SanityClient.fetchDocuments(
  [author.editor._ref, ...author.articles.map(a => a._ref)]
);
```
**The second approach is much faster**, because Sanity will cache each document individually, and return them at lightning speed.

Plus! You can keep everything in redux and skip any documents you already have!

### Never interpolate volatile values into queries

Sanity queries are just strings, so you can interpolate values easily! For example, to find a blogPost that has been released at the current time:
```js
// Avoid constantly changing values (like Date()s)
const blogPost = SanityClient.fetch(`
  *[
    _type == 'blogPost' && 
    slug == '${slug}' && 
    releaseDate<'${(new Date()).toISOString()}')
  ][0]
`);
```

See the problem? **Sanity can only cache queries when their string is exactly same.** The above code changes _every millisecond_!

Instead, you can do something like this:

```js
const dateRoundedTo(minutes: number = 15, date: Date = new Date()): Date => {
  const milliseconds = 1000 * 60 * minutes;
  return new Date(
    Math.round(date.getTime() / milliseconds) * milliseconds
  );
};

const blogPost = SanityClient.fetch(`
  *[
    _type == 'blogPost' && 
    slug == '${slug}' && 
    releaseDate<'${dateRoundedTo(15).toISOString()}')
  ][0]
`);
```

This will mean that every timestamp in a 15 minute window will produce the exact same query string, and Sanity will only have to re-generate the response every 15 minutes.

Note: for these cases, we recommend a 15 minute minimum, because Sanity's timestamp picker gives a 15 minute increment to the Editors.

**If you follow these guidelines to a T, you're going to have a really fast, snappy, organized Sanity.io app!**

## Setup Automated Testing & Deployments

#### Assumptions:
- [ ] Create React App or similar (`yarn build` creates a `/build` directory)
- [ ] Using Yarn (if npm, you'll need to sub yarn for npm in the CircleCI config)

#### Requirements:
- [ ] DNS Access
- [ ] Admin Access to a valid AWS account
- [ ] CircleCI setup and building the project

### Steps

#### Issue an SSL Certificate
1. Go to AWS Certificate Manager
2. **Ensure N. Virginia is Selected**
3. Request a **Public** Certificate
4. Add `mydomain.com` and `*.mydomain.com`
5. Click Next & Choose **DNS Validation**
6. Enter the required **CNAME** in your DNS
7. While you're waiting for the cert to be issued, head to the next steps

#### Setup Staging & Production Buckets
1. Head to S3
2. Create two buckets: `com-mydomain-staging`, `com-mydomain-production` (make sure the bucket region matches your Cert region, and leave all other settings as per defaults)

#### Setup your Cloudfront Distros
1. Head to Cloudfront
2. Create two Web Distros, using the newly created buckets as the origin for each
3. Choose "YES" for Restrict Bucket Access, Choose "Create a New Identity", choose "Yes, Update Bucket Policy"
4. Change your Viewer Protocol Policy to "Redirect HTTP to HTTPS"
5. In alternate CNAMEs, enter the CNAMES that match the origin, ie, `staging.mydomain.com` for the staging bucket, or `www.mydomain.com` & `production.mydomain.com` for the production bucket (so you can flip DNS over to www when you're ready to go live)
6. Select the custom SSL certificate that was just issued
7. Add index.html for the default root object
8. Click "Create Distribution"
9. Directly after Cloudfront setup, find the Cloudfront distro(s) you just set up, and head to the “Error Pages” tab. Select “Customize Error Response” to override the error response for 403 to return a custom error response (/index.html) with 200 OK

#### Point DNS at Cloudfront Distros
1. While you're waiting for the Cloudfront Distros to become active, head back to your DNS
2. For each Distro, point the appropriate CNAME (that you entered under "alternate CNAMEs") to the CloudFront "Domain Name" (i.e. d2j3h89fslka298vas.cloudfront.net)

#### Add wwwizer to redirect `mydomain.com` to `www.mydomain.com`
1. Add an A Record for `@`, pointing to `174.129.25.170`

#### Create an AWS Deploy User (for CircleCI)
1. Head to IAM
2. Click "Users" and then "Add User"
3. Name your user after your project
4. Select "Programatic Access"
5. Create the user with no permissions
6. Head to CircleCI, select `+ Add Project` from the left sidebar and ensure you're following the project
7. Enter the credentials into your CircleCI project env variables as: `AWS_ACCESS_KEY_ID` & `AWS_SECRET_ACCESS_KEY`
8. Head back to IAM
9. Select Policies and Create Policy
10. Using the JSON tab, your policy should look something like this:

```
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "cloudfront:CreateInvalidation",
      "Resource": "*"
    },
    {
      "Effect": "Allow",
      "Action": "s3:ListAllMyBuckets",
      "Resource": "arn:aws:s3:::*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "s3:ListBucket"
      ],
      "Resource": [
        "arn:aws:s3:::com-mydomain-staging/*",
        "arn:aws:s3:::com-mydomain-staging",
        "arn:aws:s3:::com-mydomain-production/*",
        "arn:aws:s3:::com-mydomain-production",
      ]
    },
    {
      "Effect": "Allow",
      "Action": "s3:*",
      "Resource": [
        "arn:aws:s3:::com-mydomain-staging/*",
        "arn:aws:s3:::com-mydomain-staging",
        "arn:aws:s3:::com-mydomain-production/*",
        "arn:aws:s3:::com-mydomain-production",
      ]
    }
  ]
}
```

10. Name your policy something like `myiamuser-policy`, and save it.
11. Head back to your newly created user, select "Add Permissions", choose "Attach Existing Policies Directly"
12. Search for your newly created policy, and attach it to your user.
13. Boom! Your new user can now deploy to your bucket!

#### Setup CircleCI Automatic Deploys
1. Head to your repo, and add a `.circleci/config.yml` file like so:

```
version: 2

defaults: &defaults
  working_directory: ~/repo
  docker:
    - image: circleci/node:8-browsers

jobs:
  deploy-staging:
    <<: *defaults
    steps:
      - attach_workspace:
          at: ~/repo
      - checkout
      - restore_cache:
          keys:
          - v1-dependencies-{{ checksum "yarn.lock" }}
          - v1-dependencies-
      - run: yarn install
      - save_cache:
          paths:
            - node_modules
          key: v1-dependencies-{{ checksum "yarn.lock" }}
      - persist_to_workspace:
          root: .
          paths: .
      - run: NODE_ENV=production CI="" yarn build
      - run: sudo apt-get install python-dev python-pip
      - run: sudo pip install awscli
      - run: aws configure set preview.cloudfront true
      - run: aws s3 sync build s3://com-mydomain-staging/ --delete
      - run: aws s3 cp build/index.html s3://com-mydomain-staging/ --cache-control max-age=0
      - run: aws cloudfront create-invalidation --distribution-id [STAGING_DISTRO_ID] --paths '/*'

  deploy-production:
    <<: *defaults
    steps:
      - attach_workspace:
          at: ~/repo
      - checkout
      - restore_cache:
          keys:
          - v1-dependencies-{{ checksum "yarn.lock" }}
          - v1-dependencies-
      - run: yarn install
      - save_cache:
          paths:
            - node_modules
          key: v1-dependencies-{{ checksum "yarn.lock" }}
      - persist_to_workspace:
          root: .
          paths: .
      - run: NODE_ENV=production CI="" yarn build
      - run: sudo apt-get install python-dev python-pip
      - run: sudo pip install awscli
      - run: aws configure set preview.cloudfront true
      - run: aws s3 sync build s3://com-mydomain-production/ --delete
      - run: aws s3 cp build/index.html s3://com-mydomain-production/ --cache-control max-age=0
      - run: aws cloudfront create-invalidation --distribution-id [PROD_DISTRO_ID] --paths '/*'

workflows:
  version: 2
  build-n-deploy:
    jobs:
      - deploy-staging:
          filters:
            branches:
              only: staging
      - deploy-production:
          filters:
            branches:
              only: production
```
**NOTE:** Make sure you replace the `--distribution-id` and `s3://...` bucket entries where appropriate!

2. Push to your repo. You should now see deploys happen when pushing code to branches named `staging` or `production`!

## Complete the Launch Checklist

As we're getting close to release a new website, there's a whole bunch of
requirements we need to meet to ensure the process goes smoothly. This 
documentation is designed to serve as a sort of checklist to meet for 
shipping!

### Operator Manuals & Populating Content

Hopefully, by this point your client has been preparing their content
based on your Content Guidelines, and the CMS structure is mostly set.

At this point, (around ~60% of the way through the project) you'll want
to ask you project manager to setup an Operator Manual for the project.
You should work through the document to prepare a guide that your client
can use to enter all of their content into their CMS, and understand all
of the kinks that come along with wiring their site up.

We like to use these documents to record the login credentials to any
backend services they may need, and link out to the Asset Guidelines
document too.

It's important that you force your client to do content population
themselves. Doing it for them means they won't learn how their website
works, and you'll have less time to build great work!

Give them a deadline to have content populated by. We'd suggest by the
~80% point of the deadline. You can expect they'll miss it, so work
with your project manager to apply appropriate pressure to get this
done on time.

### Quality Assurance

Around 80% of the way through the project, we should be ready to start
on visual QA. There's three key phases:

#### 1. Internal QA

Before handing off to the client, you'll ask a senior developer (like 
Hugh!) to QA the project. This person should not have coded on the site, 
and should file a bunch of QA notes in a Github Issue as checkboxes 
& screengrabs. We use this stage to catch low-hanging fruit, and apply
some last minute polish before the client sees their beautiful project!

#### 2. QA Phase 1

Once the internal QA has been merged and deployed to staging, you'll 
be ready to hand the project off to the client. Ask your project manager
to prep a QA sheet, and send through the staging link along with that
document.

Give you client a deadline to finish populating the doc. After that deadline, 
your project manager will move those tickets to a seperate part of the QA
document, so you can focus on finishing that phase in peace.

Make sure you're commenting on the document and highlighting issues
as they're finished or kicked back.

#### 3. QA Phase 2

Once you've finished the tickets in Phase 1, you'll deploy and send the 
staging link back to your client for a second round. Rinse and repeat!

Again, be sure to give them a deadline. If they don't meet it, we can't
meet their launch date!

**Hot tip:** While you're waiting for QA Phase 2 notes to be populated,
you should work through the pre-launch checklist.

### Pre-Launch Checklist

Here's a non-exhaustive list of everything you'll want to think about
before launch. Work with your project manager to ensure you're one
step ahead for all of these.

- [ ] **A11y:** Is your website accessible? Have you scanned over it with an 
accessibility tool? Can you navigate it entirely using your keyboard?
- [ ] **Mailchimp Credentials:** Does your project have an email capture? Have
you reached out to your client for login details?
- [ ] **Cross Device & Browser Testing:** You can't expect your client to do this
for you. Have you tried using your project on different browsers, and
devices?
- [ ] **DNS Access:** Have you got access to the client's domain server? You'll
need this to set the thing live, and it often takes the client days to
find these.
- [ ] **Favicon:** Does your website have a cute favicon?
- [ ] **Analytics:** Have you added in an analytics tag? Usually you'll want to
ensure your client generates this property, and gives you access.
- [ ] **Metatags:** Whats your strategy to ensure that Social Share cards (`1200px` X `627px`) are
crawlable on the site? Are you using React Snap? Does the client manage
that content in Contentful? Is it documented in the Operator Manual?
- [ ] **Bug Tracking:** Have you installed [Sentry](https://www.sentry.io) on your project? How will you
know if users encounter bugs?
- [ ] **Webfont Licenses:** Are you legally using your typefaces? Has your client
purchases licenses?
- [ ] **Cookie Consent:** Does your project use cookies? (If it uses Google
Analytics, it does). You'll want to ensure you have a cookie consent
flag installed.
- [ ] **404 Page:** What happens when the user navigates to non-existent
URL? Are they redirected, or do they see a nice 404?
- [ ] **Empty states:** Do new users of your project see a lot of empty states
when they start interacting? If so - have you added some messaging 
for those cases?
- [ ] **Google Lighthouse:** Have you profiled your website with Google 
Lighthouse too see where you can improve the initial paint, and therefore
the page ranking?
- [ ] **SEO & Google Webmaster Tools:** Have you registered & optimized your 
project with Google Webmaster Tools? Do you have a crawlable site map?
- [ ] Add a ChecklyHQ monitor to the site, and any custom APIs you have built

## Handoff an Operator Manual

TODO

## Code Best Practices

TODO
