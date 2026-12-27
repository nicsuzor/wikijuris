# wikijuris
We are creating collaborative, free, open textbooks.

The underlying concept behind these open textbooks is to make Intellectual Property & Technology Law more accessible — both physically and conceptually. Our books aim to be a complete university level textbook to replace expensive and quickly outdated commercial books.

We would love your help writing these books! Please take a look at the individual textbooks for more info on how to contribute.


### [Governing the internet: a collaborative, open course and textbook](cyberlaw/home)

[![Governing the internet: a collaborative, open course and textbook](4381851322_998492c432_o.jpg)](cyberlaw/home)


### [Australian IP Law open textbook](ausip/home)

[![Australian IP Law open textbook](pixnio-207174-5198x3465.jpeg)](ausip/home)


If you have any questions, please contact Nic at n.suzor@qut.edu.au.

**Licence grant**: The main condition of participating is that you must agree to license any of your contributions under a Creative Commons Attribution-ShareAlike licence. This enables any person to copy, modify, and distribute this book (including commercially). Importantly, however, it will always be ‘open’: anyone who distributes material based on this book must do so under the same licence.

## Site development and deployment

**`main` equals the live deployed textbook (`wikijuris.net`).** All content, workflow, and site edits are developed and fully reviewed on feature, contribution, or staging branches through pull requests. Merging a pull request into `main` is the go-live decision and expects immediate live deployment (`bundle exec jekyll build && wrangler deploy -e wiki`).

- **Preview locally**: `bundle exec jekyll serve`
- **Build static site (outputs to `public/`)**: `bundle exec jekyll build`
- **Preview a working or staging branch on `beta.wikijuris.net` (public)**: `wrangler deploy -e dev`
- **Deploy `main` to live `wikijuris.net` (on merge to `main`)**: `wrangler deploy -e wiki`

### requirements: install ruby

- Install Ruby and rbenv: `sudo apt install rbenv && rbenv install 3.3.4 && rbenv global 3.3.4 && ruby -v`
- Install bundler (from project root): `gem install bundler && rbenv rehash`
- Install: `bundle install`

