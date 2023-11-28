```mermaid
%%{
    init: {
        "theme": "forest",
        "flowchart": {
            "defaultRenderer": "dagre"
        }
    } 
}%%

flowchart LR
    subgraph content[Content]
        subgraph networking["Networking Content (Roman)"]
            networking_content[TODO]
        end
        subgraph info["Informational Graphics (Connie + Roman)"]
            hackathon_announcements["Hackathon/Sponsor Announcements\n(outgoing edges not shown)"]
            events["Event Announcements"]
            holidays["Happy Holidays from HackBU"]
        end
        subgraph info_photo["Informational Photo/Video (Joseph + Connie)"]
            event_turnout["Event Turnout/Reflection"]
        end
        subgraph entertaining["Entertaining Content (Joseph + Connie)"]
            skits[Skits/CS fun facts/etc]
            skit_adveritsements["Advertisement Skits"]
        end
    end
    events -- Once a week --> insta_posts & linkedin_posts
    skits -- Once a week --> tiktok_posts
    skit_adveritsements -- Near hackathon --> tiktok_posts
    holidays -- During breaks in events --> insta_posts & linkedin_posts
    event_turnout -- For larger events --> insta_posts & tiktok_posts
    networking_content -- Once or twice a week --> linkedin_posts
    subgraph platforms[Platforms]
        subgraph linkedin["LinkedIn (Roman)"]
            linkedin_posts["Posts (1-3 per week)"]
        end
        subgraph tiktok["TikTok (Joseph)"]
            tiktok_posts["Posts (1-2 per week)"]
        end
        tiktok_posts -. Reposted to .-> insta_reels & yt_shorts
        subgraph insta["Instagram (Connie)"]
            insta_posts["Posts (1-2 per week)"]
            insta_stories["Stories (?)"]
            insta_reels["Reels (1-2 per week)"]
        end
        subgraph youtube["YouTube (Roman)"]
            yt_videos["Videos (No schedule)"]
            yt_shorts["Shorts (1-2 per week)"]
        end
        subgraph hackkbu.org["hackbu.org (Lucy)"]
            blog["Blog (No schedule)"]
        end
        subgraph twitter["Twitter (Roman)"]
            tweets["Tweets (No schedule)"]
        end
        subgraph facebook["Facebook (Roman)"]
            facebook_posts["Posts (No schedule)"]
        end
    end
    classDef red fill:transparent,rx:10,ry:10,stroke-dasharray: 5
    class content,platforms red
```