## The second issue

## The issue

The second [issue](https://github.com/margaritahumanitarian/helpafamily/issues/372) consists of a suggestion made by [Adrian Nads](https://github.com/adriandotdev) (a project contributor) to consistently set the layout of one of the project sections as a column so that the component does not shrink on every 1024px screen size. Also, he wants to change the line that divides the two-paragraph (as shown in the image below) to have the same color as other lines in the section. Furthermore, he has noticed that the padding is exaggerated and the alignment is off, so he wanted us to change it.

![160518618-b3269b51-0c93-4eb4-8b42-fca21b302015](https://user-images.githubusercontent.com/44166746/170509751-bd36df61-2f0c-4ac5-9324-f795d8d63c16.png)

Unfortunately, our group only realized later that we had to deliver two issues during the evaluation time. That is one of the reasons for selecting the third issue and for the simplicity of this issue. Other contributors already took all other significant issues. Therefore, we will improve the design of this section on the web page, and we will develop an additional issue to compensate for the lack of complexity of this issue. We take full accountability for our mistakes. However, we successfully improved this web page and implemented the third issue.

### How important is it?

This issue was not very important. It improves the website's responsiveness and the layout, so it does not directly impact the application's architecture. However, this is an application whose primary purpose is to display information. Suppose the content of a presentation of the data is a little bit off or wired (or altogether incomprehensively, something we figgered out later, see the requirements section), that can turn off the attention of some readers. So even though we agree that this issue is "not the most important" issue of the project, it is arguably vital and a minor fix that can improve the overall quality of the project.

## Requirements

The main requirements of this issue are the same as one of the tests of the previous issue - issue one. The problem is: "As a user, I want to be able to select at least one cause so that I can donate." There are not many more restrictions regarding the requirements of this issue.
It is only necessary to fix the web page's content to be responsive enough on all the platforms and devices. We noticed that the design was not responsive on all devices - for example, an iPad Mini. Now it is. We had to change the CSS, so now, it will be responsive on most mainstream devices if the pull request is accepted.

## Design

Since we only have access to the application's front end, we cannot provide an architecture diagram.

Regarding the first issue, we only did tests; we did not fix anything. This way, to improve the design of the web page, the second issue, we
paid particular attention to how we made the plan.

Such as how they deal with hierarchy such as:

- How near do the titles come to the text?
- What is their distance from the text above them?
- Which elements/titles/text bodies are linked and which are not?"

We also tried to match the design to the existing one as requested. We had crucial attention to
alignment and whitespace to make them pixel-perfect and consistent throughout anything.

### Source code files

### Fix source code
