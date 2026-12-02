---
title: "'Read more...' Read more of what?! Write descriptive link text!"
layout: layouts/post.njk
tags: [fasthtml, links, descriptive text, accessible names, screen readers]
series: "fasthtml-web-a11y"
order: 18
permalink: "/fasthtml-web-a11y/write-descriptive-link-text/"
date: 2026-12-02
description: "Link text should be meaningful and unambiguous. Clear, descriptive link text improves both accessibility and usability for everyone."
ogImage: /fasthtml-web-a11y/social/18-descriptive-link-text.png
---

**The code to accompany this post is "[Descriptive Link Text](https://github.com/anthonycosgrave/fasthtml-web-a11y/tree/main/descriptive_link_text)". Screen reader required!**

The [2026 WebAIM Million report](https://webaim.org/projects/million/#links) found that just over **15%** of the top one million home pages contained ambiguous link text like "click here", "more" or "continue". These pages had an average of **5.3** instances of non-descriptive link text.

Sighted people may be able to scan the page and use the visual hierarchy of the layout and positioning of other elements - known as ["the Law of Proximity"](https://lawsofux.com/law-of-proximity/) - to infer the purpose of those links. This is not an option for people who rely on assistive technologies (AT) due to vision impairment or blindness. 

<table-of-contents selector="h2, h3, h4, h5" summary="Overview"></table-of-contents>

## How text links are exposed to assistive technologies
As covered at the start of the series - ["A Brief Intro to the Accessibility Tree"](../fasthtml-web-a11y/intro-accessibility-tree.md) - the accessibility tree is a specific representation of elements on a web page and is what AT like screen readers rely on to communicate the content of a web page. 

The text of a link (the HTML `<a>` element) normally provides its accessible name. In the DevTools screenshot below, the *left* side shows the DOM representation of the link and the *right* side is how the link's accessible name appears in the accessibility tree.

![Chrome DevTools showing a link with the text "Read more..." in the DOM and its accessible name in the accessibility tree.](media/link-text/accessibility-tree-name.png)

**Note: it is possible to provide and override a link's text-based accessible name as covered in [Don't create empty links](../fasthtml-web-a11y/empty-links.md) but the scope of this post is on text-based links.**

### Screen reader navigation techniques

Screen readers provide several ways to navigate web pages. Examples have been covered in earlier posts ["Landmarks Help Screen Reader Users Navigate"](../fasthtml-web-a11y/landmarks.md) and ["Use Proper Headings To Create Accessible Page Structures"](../fasthtml-web-a11y/headings.md). Most screen readers have keyboard shortcuts to navigate by element, e.g. `k` and `shift+k` to jump to the next and previous links on the page. A screen reader's "Elements List" is the current page's accessible content grouped by HTML element type, such as links, headings, buttons and form fields.

For example, the NVDA screen reader provides an Elements List through the `Insert+F7` keyboard shortcut. It's then possible to display *all* the links on the current page, allowing someone to find and activate a particular link without navigating through all the surrounding content.

Using the fictitous "Dunning-Kruger Dispatch" from all the code examples in this series, the following video demonstrates how generic and ambiguous links are presented to someone using a screen reader (NVDA).

<lite-youtube videoid="30RYEBIUNxU" title="Generic and ambiguous link text demo with NVDA" style="background-image: url('https://i.ytimg.com/vi/30RYEBIUNxU/hqdefault.jpg');">
  <a href="https://youtu.be/30RYEBIUNxU" class="lyt-playbtn" title="Play Video">
    <span class="lyt-visually-hidden">Generic and ambiguous link text demo with NVDA</span>
  </a>
</lite-youtube>

## Using the surrounding context to communicate a link's purpose
[WCAG 2.4.4 Link Purpose (In Context) – Level A](https://www.w3.org/WAI/WCAG22/Understanding/link-purpose-in-context.html) allows the purpose of a link to be determined from either:

- The link text itself.
- The link text together with its programmatically determined context.

"Read more", "Continue" and "Learn more" provide little information when encountered on their own. The purpose may become clear from the surrounding content, such as the sentence or paragraph containing the link.

*However, this does not necessarily make them easier to use.*

As demonstrated in the earlier video, there can be a lot of links with the same text. For someone to identify the one they want to follow, they may need to:

1. Return to the page content.
2. Navigate by headings to find the relevant section.
3. Have AT announce the surrounding content to establish which link they need.
4. Locate and activate the link.

This additional navigation and reliance on memory are repeated for every ambiguous link. As the number of links and amount of surrounding content increase, so does the effort required to identify them.

Context can help establish a link's purpose, but *descriptive link text removes the need to rely on that context*.

## Using link text alone to communicate its purpose

[WCAG 2.4.9 Link Purpose (Link Only) – Level AAA](https://www.w3.org/WAI/WCAG22/Understanding/link-purpose-link-only.html) requires identifying the purpose of each link from its text alone, i.e. the link should make sense when encountered on its own, without relying on surrounding content.

For example, in the earlier Dunning-Kruger example, instead of using "Read more" as the link for an article, use the *article heading text itself*.

It also means the same text appears in both the Headings section and Links section of the Elements List. Whichever navigation method someone uses, they can identify the same destination. This is a very easy way to achieve a AAA level of conformance for not a lot of effort.

<lite-youtube videoid="Fb5TrByO1jI" title="Descriptive link text demo with NVDA" style="background-image: url('https://i.ytimg.com/vi/Fb5TrByO1jI/hqdefault.jpg');">
  <a href="https://youtu.be/Fb5TrByO1jI" class="lyt-playbtn" title="Play Video">
    <span class="lyt-visually-hidden">Descriptive link text demo with NVDA</span>
  </a>
</lite-youtube>

## Writing descriptive link text
Link text should tell people what they can expect to find if they follow the link. Ideally, the text should make sense when encountered on its own.

Here are some recommendations for writing descriptive link text:

- **Avoid ambiguous phrases.** Avoid relying on phrases like "Click here", "Learn more", "Read more" or "Continue" to communicate a link's purpose.
- **Put unique distinguishing information first.** "XYZ: An introduction" is easier to distinguish than "Read more about XYZ".
- **Keep it simple.** Avoid unnecessary jargon and complicated wording.
- **Keep it concise.** Link text should provide enough information to identify its purpose without becoming unnecessarily long.
- **Avoid redundant wording.** Phrases such as "link to" are unnecessary because screen readers announce the element's role as a link.
- **Avoid using URLs as link text.** URLs are not always human-readable to begin with, and some screen readers may announce them *character by character*, which can be a far from ideal user experience.  

### Links to files and other resources
When linking to downloadable files or non-HTML resources, include enough information to identify the resource and its format.

For example:

- Instead of "Click here to download", use "Download our get rich-quick scheme 2027 (PDF)".
- Instead of "View presentation", use "Paying your taxes (PowerPoint)".

This lets someone identify both the resource and its format *before* following the link.

If you are using images as links, see the earlier post ["Don't create empty links"](../fasthtml-web-a11y/empty-links.md) for explanations and techniques to ensure that the link has an accessible name.

## Avoid creating separate visual and accessible versions of the same link
It may be tempting, due to design preferences or even space limitations, to use short link text like "Read more" and then provide a more descriptive but *actually different* accessible name via a technique like `aria-label` or `"visually hidden"` for people using AT. See the earlier posts ["Don't create empty links"](../fasthtml-web-a11y/empty-links.md) and ["Don't create empty buttons"](../fasthtml-web-a11y/empty-buttons.md) for more on both techniques.

**`visually hidden`** is also known as `sr-only` in some CSS frameworks where `sr` stands for **S**creen **R**eader.

This is how the link text would appear to a sighted person:
![A screenshot of the rendered HTML that shows a link with text Read more. It demonstrates that the visually hidden text is not visible to a sighted person.](media/link-text/visually-hidden-link-text.png)

The `"visually hidden"` CSS technique keeps the text in the DOM and exposed to the accessibility tree:  
![A screenshot of the DOM showing a link with the text Read more and the span of visually hidden text about should you accept a LinkedIn invite from your robovacuum?](media/link-text/visually-hidden-dom-text.png)

The alternative option `aria-label` **overrides** the link text and replaces it in the accessibility tree:  
![A screenshot of the DOM showing a link with the text Read more and the aria-label text about should you accept a LinkedIn invite from your robovacuum?](media/link-text/aria-label-text.png)

Here is how the link appears in both instances in the Elements List:  
![A screenshot that shows the NVDA Elements List showing how the full text is Read more about should you accept a LinkedIn invite from your robovacuum. There are several other links that also start with Read more in the Links list.](media/link-text/vh-aria-text-elements-list.png)

The issues to be aware of with this approach:

1. Not everyone who uses a screen reader has low vision or is blind; people with conditions like dyslexia may also use one. The two versions can create a confusing disconnect between the shortened on-screen text and what the screen reader reports as the link. 
2. It may cause issues for some speech recognition/voice control software if the visual link text a person sees does not match the accessibility tree name the software is using.  
3. People who rely on [screen magnification software](https://www.youtube.com/watch?v=5dqHy0qQ8JM) may lose the context of the surrounding content.  
4. `aria-label` has known translation issues. See Adrian Roselli's ["aria-label Does Not Translate"](https://adrianroselli.com/2019/11/aria-label-does-not-translate.html#Update07).  
5. Possibly in violation of [2.5.3 Label in Name – Level A](https://www.w3.org/WAI/WCAG22/Understanding/label-in-name.html) by having a mismatch between the visual and "hidden" parts of the link text.  
6. From a development perspective, it means there are two versions to maintain.  

### A note on underlining links
A source of contention between visual aesthetics and accessibility are designs that remove the underlines. It has been covered in a subsection of the earlier post ["Do not rely on colour alone"](../fasthtml-web-a11y/do-not-rely-on-colour-alone.md#links-without-underlines). To recap:

1. Underlining on links is a long-standing web convention. Their removal can cause confusion for some people.  
2. Revealing the underline, i.e. communicating that it is a link, on mouse hover hides that information from people who cannot use a mouse.  
3. People using voice control/speech recognition software use the visible text of a link as part of the voice command to activate it. Removing the obvious visual indicator of links makes this much harder for them to do. 

## WCAG Success Criteria

The following WCAG success criteria relate to the topics covered in this article.

**[2.4.4 Link Purpose (In Context) – Level A](https://www.w3.org/WAI/WCAG22/Understanding/link-purpose-in-context.html)** – The purpose of each link can be determined from its text alone or together with its programmatically determined context.

**[2.4.9 Link Purpose (Link Only) – Level AAA](https://www.w3.org/WAI/WCAG22/Understanding/link-purpose-link-only.html)** – Provides a mechanism for identifying the purpose of each link from its text alone.

**[2.5.3 Label in Name – Level A](https://www.w3.org/WAI/WCAG22/Understanding/label-in-name.html)** – The accessible name of a component must contain the text presented visually.

**[4.1.2 Name, Role, Value – Level A](https://www.w3.org/WAI/WCAG22/Understanding/name-role-value.html)** – User interface components must expose their name, role and state or value programmatically.
