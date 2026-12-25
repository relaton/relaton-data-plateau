# frozen_string_literal: true

source 'https://rubygems.org'

# Migrated PLATEAU flavor (pubid-canonical index-v2) now on relaton main,
# with pubid on main (its Latin-parsing changes the flavor consumes).
gem 'relaton', git: 'https://github.com/relaton/relaton.git', branch: 'main'
gem 'pubid', git: 'https://github.com/metanorma/pubid.git', branch: 'main'

# Producer-side fetchers. The shared crawler workflow (relaton/support
# crawler.yml) runs `bundle exec relaton-fetch <dataset>` once this line is
# present; revert this line to roll back to crawler.rb.
gem "relaton-fetch", git: "https://github.com/relaton/relaton-fetch.git", branch: "main"
