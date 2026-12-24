# What is this?
Got frustrated by the lack of edit function on Bluesky (back when I started working in it there wasn't an edit function anyway) so I made my own post editor for Bluesky. 

# What does it do?
You can edit a post. What is currently supported:
- text
- images (alt text included)
- display links
- cards

# What it can't do... yet
- Thread editing
- quoted posts

# How does it work?
Save the script to your computer, load it locally with any browser you like.  
You'll need your @handle, an app password (no workaround for this yet), and a post URL (works with a bsk.app url, the at:// address or just the post slug [aka the last part of a post url] will do).  
Your post will then load, and you'll be able to edit it as you like. Correct a typo, add/remove/reorder images, add links. One you're done, hit **Review Changes**. It'll show you what the post will be, you'll have two options:
1. Keep the post edit history in the PDS record  
  **Warning: anyone can make their own PDS records, so it's easy to fake.**
3. Download a backup of your post record to restore it in case something goes wrong (it shouldn't... but you never know).

# Limitations
- It's not compatible with the official edit function, you will loose interactions count on your posts (the actual interactions aren't really lost)
- Any saved history will not be visible in the official app (or third-party clients)
- As the edit actually recreates Atmosphere records, the bluesky clients will show a little warning under edited posts about the date of the post not being identical to the self declared date. This is normal.
