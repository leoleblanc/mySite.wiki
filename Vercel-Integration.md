To deploy my website, I decided to go with Vercel. As I'm using the Next.js framework, that felt like it made sense.

I then decided I wanted to do GitHub Actions, and to do that I had to go into Vercel and disable the automatic building there (since it was going to build twice for every commit). That is a waste of resources, so I did away with that.

Unfortunately, building on Vercel is significantly faster, and I may end up going back to that. But then... How do I make Vercel only build after my GitHub Actions finish? That's what I need to solve for.