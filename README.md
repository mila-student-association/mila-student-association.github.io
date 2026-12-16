# Mila Student Association Website

## Template

This website is based on Alex Hernandez-Garcia site and derivations (ML4Cryo, Julia Kaltenborn's Website).

## Installation

The following packages/software are needed to build the website:
- bundle
- sass stuff
- ruby
- gem

## Commands for building

Ideally run the following commands in separate terminal tabs. 

Build it (needs to be done evertime you change configs, yamls, etc.)
Builds to path/to/_site

```
bundle exec jekyll build --watch
```

Run website (in separate terminal) e.g. http://127.0.0.1:4000

```
bundle exec jekyll serve --incremental
```

## CSS structure

Change styles here (Jekyll compiles them automatically):

_sass/mystyles.scss

Bulma itself is in _sass/bulma. Do not edit it.

## To do

- [ ] Events page: add a calendar
- [ ] Homepage: add our partners (student unions, e.g. AÉDIROUM)
- [ ] Team page: divide the team into board and steering committee, and add past boards
- [ ] All pages: add a floating "Join AÉM" button
- [ ] Resources page: add general assembly notes, and decide how to keep them private (everything on this website is public)
