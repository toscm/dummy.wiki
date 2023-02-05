The UI is build from 4 main components: [[#Navbar]], [[#Tabset]], [[#Breadcrumbbar]] and [[#Footer]]. Those components are arranged in the following structure:

<a href="img/UI_Layout.excalidraw.svg"><img src="img/UI_Layout.excalidraw.svg" height="200px"></a>

The Tabset contains all [[#Tabs]] that exist in IMLUI, however, by default only the [[#Home-Tab]] is visible. Both, Navbar and Footer contain links, which, whenever clicked, hide the currently displayed Tab and instead make the linked Tab visible. Whenever a new Tab becomes visible, the Breadcrumbbar is updated automatically, to reflect the current position in the [[#Tabset-Hierarchy]].

**🛠️TODO**: fill out remaining sections

## Table of Contents <!-- omit in toc -->

- [Tabset](#tabset)
- [Navbar](#navbar)
- [Breadcrumbbar](#breadcrumbbar)
- [Footer](#footer)
- [Tabs](#tabs)
- [Tabset-Hierarchy](#tabset-hierarchy)
- [Principles](#principles)

## Tabset

## Navbar

## Breadcrumbbar

## Footer

## Tabs

## Tabset-Hierarchy

## Principles

+ __Don't make me think__: the webapp should be self-explanatory and intuitive to use, i.e. users should understand the purpose of the app and each component in it without having to think about it.
+ __Take advantage of conventions__: use standardized appearance for elements if there is one
+ __Names should simple and concise__
+ __Clarity trumps consistency__
+ __Make it obvious what's clickable__: everything that can be clicked must be clearly recognizable as such.
+ The site must work on all common devices, i.e. Smartphones, Tablets and Monitors.
+ __Keep the noise down__: remove (or hide) ALL unnecessary information from a page. Omit needless words.
+ __Format text to support scanning__:
  + Use plenty of heading
  + Format heading correctly, i.e. huge size differences and much closer to the section they introduce than to the section they follow.
  + Avoid long paragraphs (known as "wall of words")
  + Use listings wherever possible
  + Highlight key terms (sparingly)
+ __Add help Icons to every (plain text) user Input__
+ __Prefer examples over theoretic explanations__
+ __The Homepage must answer the five W-questions__:
  + What is this site?
  + What can I do here?
  + What do they have here?
  + Why should I be here and not somewhere else?
  + Where do I start?
  Ideas:
    + Carousel of DLBCL, machine learning, etc. and overlay text "Predict, Compare, Explain - use machine learning methods to make prediction for DLBLC. Accompanied with intuitive visualizations and explanations". Figure caption should contain links to "Predict", "Compare", "Explain".
    + Page Header with
      + a tagline (h1): "Making machine learning interpretable"
      + a welcome blurb (h2), i.e., a terse description of the site, displayed in a prominent block on the Home page: "imlui provides a graphical user interface to apply and explain machine learning methods to diffuse large b-cell (DLBCL) data"
      + learn more content, i.e., multiple images or videos with short texts like
        + VID: "Short introduction video explaining how to get the most out of the IML UI for DLBCL."
        + IMG: "Multiple models on the same set of samples."
        + IMG: "New samples. Choose from more than 15 different models published from 1998-2022."

The above principles are inspired by / derived from the direct citations of the book "Don't make me think" from Krug, 2014, 3rd edition:

+ *[...] as far as is humanly possible, when I look at a Web page it should be self-evident. Obvious. Self-explanatory. I should be able to "get it" - what it is and how to use it - without expending any effort thinking about it.*
+ Things to avoid are:
  - *cute or clever names, marketing-induced names, company-specific names, and unfamiliar technical names.*
  - *links and buttons that aren't obviously clickable*
+ *The fact that the people who built the site didn't care enough to make things obvious - and easy - can erode our confidence in the site and the organization behind it.*
+ *We don't read pages. We scan them.*
+ *We don't make optimal choices. We satisfice.* (I.e., *In reality, [...] we don't choose the best option - we choose the first reasonable option [...].)
+ *Faced with the fact that your users are whizzing by, there are some important things you can do to make sure they see and understand as much of what they need to know - and of what you want them to know - as possible:*
  - *Take advantage of conventions*
    - *Users expect the logo identifying the site to be in the top-left corner [...] and the primary navigation to be across the top or down the left side*.
    - *Many elements have a standardized appearance, like the icon that tells you it's a link to a video, the search icon, and the social networking sharing options.*
  - *Create effective visual hierarchies*
  - *Break pages up into clearly defined areas*
  - *Make it obvious what's clickable*
  - *Eliminate distractions*
  - *Format content to support scanning*
+ *Eye-tracking studies of Web page scanning suggest that users decide very quickly in their initial glances which parts of the page are likely to have useful information and then rarely look at the other parts - almost as though they weren't there. (Banner blindness - the ability of users to completely ignore areas they think will contain ads - is just the extreme case.)*
