I know that for my website, what I intend to use is:
* Next.js
  * This is for the frontend and backend. The frontend will use typescript, and the backend will be Node.js. I'm choosing Next.js because I've used that technology stack before, and know that it can support what I need (pages, static rendering if I want that, etc.)
My understanding for everything below is a bit rocky, but here's how I see it...
* Amazon Web Services
  * To host the site, I believe I need to push code to S3, and I'll need to host the backend on EC2. I'm choosing AWS for both because I believe it to be the most cost effective way to do what I need, which is to host a basic site
* Nginx
  * I need this to redirect from Amazon's stuff (cdn links or whatever) to my personal domain

As far as I see it, those are the REQUIREMENTS. Nice to haves will be to integrate...
* Jest and Cypress
  * To showcase automated testing knowledge
* CMS
  * Which one I'm unsure, but since I'm hosting on EC2 it makes sense to be headless so I can remote in and make adjustments. But maybe that's not quite why I should use headless
* PostgreSQL
  * To put an example table?

5/20/25 UPDATE
I have decided I want to get the site up and running as soon as possible. While it would be nice to include infrastructure as well, at the moment that is a stretch goal. With this in mind, I am currently deliberating between using Github Pages and Vercel.

6/3/25 UPDATE
I've decided on Vercel. I'm going to update frontend to make it much more pleasing on the eyes, but for now a prototype is out there~