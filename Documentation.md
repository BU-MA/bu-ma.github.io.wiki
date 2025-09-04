I've decided to centralize a lot of the important documentation into this wiki, rather than leaving codes throughout the code. My hope is that in the future, new leadership should be able to maintain the website without needing significant knowledge in web development.

# Home Page

# About Page

## Current Leadership

The "current leadership" section of the page is contained within the `<section>` with `id="leadership"`. Each profile is an `<article id="profile-card">`, and sits within the `<div id="leadership-grid">`. To add a profile entry, insert the following code:
```
                <article class="profile-card">
                    <div class="profile-img"><span>/PATH/TO/YOUR/PHOTO</span></div>
                    <h3>YOUR NAME HERE</h3>
                    <span class="profile-title">YOUR ROLE ON THE E-BOARD HERE</span>
                    <p class="profile-blurb">DESCRIPTION OF YOURSELF HERE</p>
                </article>
```
To add a photo, upload a photo under `/src/about/photos/` and replace `/PATH/TO/YOUR/PHOTO` with the absolute path to your photo.
# Events Page

# Contact Page

# Adding New Pages

# CSS and Themeing