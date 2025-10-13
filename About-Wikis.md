This is a guideline for me to introduce the concept of wikis

# A look at this page

The image below was just snippet and pasted, no coding required.

<img alt="view of the github wiki page editing bar" src="https://github.com/user-attachments/assets/8b802ce7-d34e-4174-8da7-bc632733911c" />

# Main Takeaways: A tool for 'all the ongoing discussion'

* [Wikis](https://docs.github.com/en/communities/documenting-your-project-with-wikis)
* [What is it?](https://docs.github.com/en/communities/documenting-your-project-with-wikis/about-wikis)
* [It is not the project website!](https://docs.github.com/en/pages)

# Under the Hood

* [A Git repo](https://docs.github.com/en/communities/documenting-your-project-with-wikis/adding-or-editing-wiki-pages#adding-or-editing-wiki-pages-locally)
* [A library in a server](https://github.com/github/markup)
  * Mostly [Github flavoured Markdown](https://github.github.com/gfm/) (it is used in the rest of Github as well)
  * But you may also like [other syntaxes](https://github.com/github/markup#markups)
  * Like [AsciiDoc](https://docs.asciidoctor.org/asciidoc/latest/syntax-quick-reference/#includes) for professional editing

<img alt="screenshot of the github wiki checked out as a repo in Eclipse with history" src="https://github.com/user-attachments/assets/cf136254-ea81-485e-9712-ef985e32bba8" />


# Content

Recommended: [Communicate using Markdown](https://github.com/skills/communicate-using-markdown) course. Free and to the point.

* [Layout test](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github)

  * [Syntax](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)
  * [Mentioning People](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax#mentioning-people-and-teams)
  * [Mentioning Work Items](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax#referencing-issues-and-pull-requests)
  * [Autolinks](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/autolinked-references-and-urls)

* [Strong visuals](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams)

* Use Cases:
  * [Maps for PH topography](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams#creating-geojson-and-topojson-maps)
  * [3D Models for DICOM examples](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams#creating-stl-3d-models) - use [DicomToMesh](https://github.com/eidelen/DicomToMesh/)
  * [Diagrams](http://mermaid.js.org/)
    * Management
      * [Stakeholder Diagram](http://mermaid.js.org/syntax/quadrantChart.html) - [Standard Stakeholder Mapping](https://en.wikipedia.org/wiki/Stakeholder_analysis#Stakeholder_mapping)
      * [Brainstorming Mindmap](http://mermaid.js.org/syntax/mindmap.html)
      * [Visualising a project plan, e.g. from Todoist or Tickets](http://mermaid.js.org/syntax/gantt.html)
    * Clinical Development
      * [Patient Journeys](http://mermaid.js.org/syntax/userJourney.html)
      * [Process Flow](http://mermaid.js.org/syntax/flowchart.html)
    * Technical Development
      * [System Interaction](http://mermaid.js.org/syntax/sequenceDiagram.html)
      * [Referral State](http://mermaid.js.org/syntax/stateDiagram.html)
      * [Relations among Profiles and Resources](http://mermaid.js.org/syntax/classDiagram.html)
      * [Merge Plan](http://mermaid.js.org/syntax/gitgraph.html)
    * Whatever else...

# Automation

Since this is just a git repo with text, we can run scripts that generate reports into the wiki. This is great to find out what is going on. Since diagrams are also just text, we can have reports with diagrams.

