FROM ruby:4.1.0-slim

# Install system dependencies for Rails
ENV DEBIAN_FRONTEND=noninteractive
RUN apt-get update -qq && apt-get install -y \
    build-essential curl \
    sqlite3 libsqlite3-dev \
    libvips \
    libyaml-dev \
    libssl-dev \
    libmsgpack-dev \
    git-core \
    && rm -rf /var/lib/apt/lists/*

# Set working directory
WORKDIR /app

# Remove the bundled rdoc before installing Rails, so only one copy can load
RUN rm -rf /usr/local/lib/ruby/gems/4.1.0/specifications/rdoc-*.gemspec \
           /usr/local/lib/ruby/gems/4.1.0/gems/rdoc-* \
           /usr/local/lib/ruby/gems/4.1.0/plugins/rdoc_plugin.rb

# Install Rails gem to ensure 'rails' command is available
RUN gem install rails -v '~> 8.1'

# Copy the rest of the application code (if any)
COPY . .

# Expose port 3000 for Rails server
EXPOSE 3000

CMD ["just-rails-8/setup.sh"]

