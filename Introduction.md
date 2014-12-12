**(tl;dr) This is about CKEditor 5, the next generation editing solution for web applications.**

CKEditor has made a long road in more than 11 years of its existence. During this time, it has been perfected in many aspects, becoming a rock-solid solution for web applications.

The web changed during these years. New standards emerged together with new ways to consume information and socialize. A much stronger understanding about the value of web content has been developed, for the benefit of the present and the future of the world. JavaScript finally showed its power in the everyday life of people and the web technology evolved to become the first mandatory option for modern software.

All the above drove the creation of our current solution, CKEditor 4. It's a modern and powerful application, which leads innovation in the web editing environment. Still we think that a drastic move is necessary, to efficiently fulfill the expectations the world have today and in the future from us. That's all about CKEditor 5, in fact.

## Why CKEditor 5?

**(tl;dr) To keep leading on innovation. Everything is to be re-thought.**

CKEditor 5 represents a strong change on both strategy and design. The whole application is to be rethought on every single aspect and a new proposal that satisfies the current and future needs of our community is to be put in place.

While CKEditor 4 is a great solution, we feel that its has limitations that make our goals hard to achieve. At the same time, it is still way too connected to problems of the past, which in any case are still current, but we would like to change our position and think about current problems that will shape the future.

Still CKEditor 4 is a great piece of code and contains lots of innovative features. We understand that good part of its code will be ported to CKEditor 5, but still we'll review every single byte coming from it, cleaning it up and changing what deserves changing.
## Requirements

### Performance

**(tl;dr) Focus mainly on UI rendering, download and initial loading.**

CKEditor is not a performance intensive application. Still there are a few aspects that required attention, to bring a better overall user experience:

* UI rendering must be fast and react naturally to user actions. This includes panels, dialogs, pop-outs, balloons, etc.

* Initial loading must be fast. The editor must be ready to use in a blink.

* Commands must execute fast.

* Download performance must be optimized and smart download solutions must be considered, to reduce its impact on the overall page load.

There is still a lot of attention from our users regarding the last point, so we must understand what are the possibilities to have less bytes to download, keeping the same quality (the tricky part).

### Devices

**(tl;dr) Targeting browsers and apps in desktop, tablets and smartphones.**

It's no news that CKEditor 5 is targeted to desktop workstations and notebooks, widely supported by its predecessor version. No news as well that the world changed and that the web is now delivered to an enormous range of different devices, from tablets, to smartphones, to washing machines. Even hybrid solutions are provided, like mixed tablet-notebooks.

While we're not focused on washing machines (yet!), tablets and smartphones are definitely of our interest, including their hybrid variations.

### Backwards Compatibility

**(tl;dr) A solution for compatibility with CKEditor 4 must take place. Either API alignment, upgrade tools or documentation. In the other hand, features don't have to be ported as is and some may even be missing.**

It must be taken in consideration that the market has already many solutions incorporating CKEditor. Therefore our community expect to have a solid long term solution from us, counting on upgrading being a doable and manageable task.

While CKEditor 5 will be a strong review on its whole code and proposal, a solution for backwards compatibility with CKEditor 4 must take place. The solution doesn't have forcibly to fit the xcopy approach. It can also be a set of tools and documentation that guide developers on how to proceed with upgrading their installations. This touches both editor creation code and custom plugins.

The goal is making CKEditor 4 to 5 upgrading as simple "as possible".

#### Features Compatibility

When it comes to features instead, we're not planning to have a one-to-one alignment between CKEditor 4 and 5. In fact, we'll be taking the occasion to reduce the  API, the number of features and configuration options so we can make things simpler. We would also like to deprecate features that don't fit any more in the modern web, or that bring little to no effective benefit to our users. 