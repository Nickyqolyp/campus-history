---

title: UNM Statues
author: Nickolas Quintana
layout: essay
popup-teaser: Walking around The University of New Mexico campus have you wondered about the art, "Why this piece", or what the meaning of them are. Let's break it down, the common meaning of each is to represent the common culture of New Mexico; the identity, education, nature and community experiences and culture.
card-description: lets begin with Mains statues of UNM , the Lobo statue, it is John Tatschl's Lobo statue erected in 1947. This caused a trend causing various other lobo statues to have appeared on the campus in the following years. This was all caused by a Lobo looking over the west side of campus, upspringing the craze to surrounding lobos in various sizes, as well as bringing home a school mascot.
header-image: lobo-header-1.jpg
header-title: The Lobo Statues
header-position: 0px
category: Public Art
start:                                   # the year your story begins, shown on the map

# Leave this line as it is.
layout: essay
---

Among the numerous public art installations on campus, you'll encounter many iterations of the University's mascot, the Lobo. First suggested in 1920, the Lobo is a recognizable and beloved school symbol, representing teamwork and fearlessness.[^mascot] Let's take a tour of the statues around campus.

{% include images/figure.html class="img-center" width="100%" height="100" caption="One of the smaller _Spirit of the Lobo_ statues posed near the Duck Pond" image-path="lobo-snow-1.jpg"%}

## Lobo In Tight Grove

{% include images/figure.html class="img-center" width="100%" height="100" caption="Sculpture Dedication. December 8, 1997." image-path="lobo-tight-grove-5.jpg"%} 

Where might you encounter a real Lobo? While it is unlikely you'll ever stumble across a Mexican grey wolf in the wild, you _can_ find them in the mountain ranges of New Mexico. But, with a bit of wonder, you can imagine encountering one in its natural habitat with a visit to the Lobo in Tight Grove. Situated among century-old ponderosa pines, you'll find the UNM Lobo surveilling the corner of University and Central. The statue, sculpted by Michelle Middleton and cast by Richard Wortman, was a gift from the Alumni Association in 1997 to commemorate its 100th anniversary. [^tightgrove]

The Lobo finds an apt home in the man-made forest on the edge of campus. Tight Grove, a cluster of ponderosa pine trees and Rio Grande cottonwoods transplanted from the Sandia Mountains, was created by and named for then-University President William George Tight and the students who transplanted the trees in 1905.[^tightgrove2] Tight Grove and the Lobo statue serve as a peaceful retreat on campus and a reminder of the state's natural beauty. 
 
{% include scrollybox/bg.html
  height="120"
  image-url="lobo-tatschl-01.jpg"
  pre-box-space = "50vh"
  font-size = "250%"
  line-height = "150%"
%}
{% include images/figure.html
  class="img-center"
  width="100%"
  caption="Replace this caption. Say why the image matters, not just what it shows, then cite where you found it: [Center for Southwest Research](https://econtent.unm.edu/), collection and box number."
  image-path="sample-archive-photo.jpg"
%}

Every image needs a caption, including this one. A caption should explain what the reader should notice and where the image came from. Captions accept Markdown, so use `[source](https://example.com/)` to link to a digital collection whenever the image has an online home.

## What Changed

Use this section to explain change over time. What did your topic used to be? How did people use it, describe it, fund it, argue about it, rename it, neglect it, preserve it, or forget it?

This is a good place to connect your specific topic to a larger campus pattern: enrollment growth, architecture, student life, race, gender, labor, protest, public memory, administration, technology, or access.

<!-- Carousel: use when you have three or more images that belong together but do not
     each need their own paragraph. Images are split on commas, captions on the | character.
     Carousel captions are plain text: Markdown links will NOT work here, so write out
     the collection name and box number instead of linking. -->

{% assign images =
"sample-archive-photo.jpg,
sample-second-photo.jpg,
sample-primary-source.jpg" | split: ','
%}

{% assign headers =
"Replace with a short slide title,
Replace with a short slide title,
Replace with a short slide title" | split: ','
%}

{% assign captions =
"Replace this caption. Explain what this slide shows and why it matters. Center for Southwest Research, collection name, box number.|
Replace this caption. Every slide needs one. Center for Southwest Research, collection name, box number.|
Replace this caption. Plain text only in carousels, so spell out the source instead of linking. Center for Southwest Research, collection name, box number." | split: '|'
%}

{% include images/carousel.html
  images=images
  headers=headers
  captions=captions
%}

Delete the carousel if you do not have a set of images that works this way. Three related photographs, a series of floor plans, or a run of newspaper clippings are all good candidates. Two images that need to be compared directly are usually better as a pair than as a carousel.

## Evidence

Use this section to show readers a document, not just a photograph. Scanned letters, meeting minutes, ledgers, clippings, and blueprints all reward close looking, and they prove you spent time in the boxes.

<!-- Portrait documents are the exception to the full-width rule. A tall scan at 100%
     is over 1200px tall and swallows the screen, so center it and leave it near 55%.
     Keep it centered, not floated. -->

{% include images/figure.html
  class="img-center"
  width="55%"
  caption="Replace this caption. Tell readers what to notice in the document and why it changes how they should understand your topic. Cite the collection, box, and folder."
  image-path="sample-primary-source.jpg"
%}

Explain what the document says, what it does not say, and how it fits the story. A source you actually read and explain is worth more than three you only mention.

## Why This History Matters

End by returning to the present. How should readers see this campus place, person, organization, object, or event differently after reading your essay? Point to continued use, memory, loss, gaps in the archive, or campus change rather than announcing a conclusion.

{% capture bibliography %}
- Replace this with your first source. Include enough detail that someone else could find it: collection name, box, and folder for archival material.
- Replace this with your second source.
- Replace this with your third source.
{% endcapture %}

{% include typography/bibliography.html
  title="Bibliography"
  content=bibliography
%}
