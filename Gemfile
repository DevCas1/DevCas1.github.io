source "https://rubygems.org"

# `github-pages` pins the exact Jekyll version (3.10) and plugin set that
# GitHub Pages runs in production, so `bundle exec jekyll build` locally
# produces the same output as the published site.
gem "github-pages", group: :jekyll_plugins

# Ruby 3 no longer ships WEBrick, which `jekyll serve` needs.
gem "webrick", "~> 1.8"

# Internal link/image checking for CI. External URLs are skipped so that
# third-party downtime can never fail a deploy.
gem "html-proofer", "~> 5.0"
