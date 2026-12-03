# Scheduling a blog post

Your site can publish a blog post on a date you choose, even while your computer is off.

## Each time you schedule a post

1. In GitHub Desktop, choose **Current Branch > New Branch** and give it a name like `dec-14-solar-hoa`.
2. Add the new post to `blog/`, and make the matching changes to `blog/index.html` and `sitemap.xml`.
3. Commit, then click **Publish branch**.
4. Click **Create Pull Request**. GitHub opens in your browser.
5. In the description box, add one line with the date (and, if you like, the time) in Arizona time:

   ```
   /schedule 2026-12-14
   ```

   or

   ```
   /schedule 2026-12-14 09:30
   ```

   A date with no time goes live at about 7:00 AM Arizona time.
6. Click **Create pull request**. That's it.

## What happens next

- Once an hour, GitHub checks for scheduled posts. When the date and time arrive, it merges the post into your site and GitHub Pages republishes it. Expect it to go live within about an hour of the time you set; GitHub's scheduler sometimes runs late.
- If something stops the merge (for example, two posts edited the same line of `blog/index.html`), GitHub leaves a comment on that pull request instead of publishing it.
- To change the date, edit the `/schedule` line in the pull request description. To cancel, close the pull request.
- To publish right away instead, just click **Merge pull request** yourself.

The setup lives in `.github/workflows/publish-scheduled-posts.yml`.
