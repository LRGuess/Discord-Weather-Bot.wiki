## How to read
This is an in-depth explanation for the commits in the Version 3.1.5 "Visual Revamp" branch, explaining bot development since V2.5.0 until the end of support for this version.

To read this section:
- Bullet points represent the additions to the bot that occurred on that commit / day.
> ▶ These are commits, usually to display the order the changes took place.  
Example:  
> ▶ Explanation for commit 1  
> ▶ Explanation for commit 2  
> ▶ Explanation for commit 3  

## Version 3.1.5 - "Visual Revamp"

![Static Badge](https://img.shields.io/badge/V%203.1.5-4f0094) ![Static Badge](https://img.shields.io/badge/Unsupported-a60008)

![Static Badge](https://img.shields.io/badge/Apr_6th,_2024-c75a00) - ![Static Badge](https://img.shields.io/badge/June_8th,_2024-c75a00)

[Version 3.1.5](https://github.com/LRGuess/Discord-Weather-Bot/tree/Version-3.1.5) was an exiting update for the weatherbot. It's primary purpose was to make the look and feel of the weatherbot a lot nicer. At the time, the bot would answer in plain text, and it was honestly kind of sad. The current format was also not suitable for responses of a larger scale, and all the info would kind of just be packed onto one or two lines of text, making the responses look visually unpleasing. The `/format` command also did absolutely nothing, so it was about time to get that running as well. Below is an in-depth explanation of each date an commit providing more insight into Visual Revamp.

***

### Apr 6, 2024

![Static Badge](https://img.shields.io/badge/264abcb-008dce) ![Static Badge](https://img.shields.io/badge/03d1e55-008dce)

These two commits were created right after the end of support for V2.5.0, as support for this version started. In these commits, we make `/suntimes` look a lot nicer by adding discord timestamps instead of plain text times. This also helps because it adapts the hour the the user's timezone, not just the server timezone.

- `/suntimes` returns time in discord timestamp

Commits:  
> ▶ Added part 1 of converting time of discord timestamp.  
> ▶ Part 2 of converting time to discord timestamp and uses `ctx.response.defer()` to acknowledge the interaction.  

***
