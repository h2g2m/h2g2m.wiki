Welcome to the h2g2m wiki!

# Core functionalities and guidelines for a minimum lovable product

* Texts can be created and edited and deleted (if no annotations refer to them).
* Texts are always public.
* One can create, edit and delete an annotation that refers to a text.
* Annotations are either public (default) or private.
* We think of a private annotation as an unfinished the user does not want to publish (yet).
* Annotations become private by being encrypted.
* By default, we encrypt and decrypt the private annotations for a user automatically. 
* Encrypted annotations are not publically displayed. 
* The database model for the texts remains as it is, i.e. two different editions of a text are two texts.
* Similar texts are displayed to the user as such. 
* On a technical level, annotations can still refer to multiple texts, but the interface for this will be deactivated.
* All versions of an annotation are stored (but are not yet displayed in the interface).
* All versions of a text aare stored (but are not yet displayed in the interface).
* The discussion function will be dropped.
* The user is encouraged to start a discussion on stackexchange, see #24, but we do not plan to become another portal like this. 
* Texts and annotations can be searched.


# Brainstorming Overlay

* use https://github.com/mozilla/pdf.js instead of native plugins
* use https://khan.github.io/KaTeX/ for LaTeX rendering