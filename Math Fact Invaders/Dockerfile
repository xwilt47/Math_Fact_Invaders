# Use a small Apache image to serve the static site
FROM httpd:2.4-alpine

LABEL maintainer="Math Fact Invaders <xwilt47@gmail.com>"

# Copy site files into Apache html directory
COPY . /usr/local/apache2/htdocs/

# Set proper permissions for Apache to read the files
RUN chmod -R 755 /usr/local/apache2/htdocs

# Configure Apache to listen on port 8080
RUN echo 'Listen 8080' > /usr/local/apache2/conf/extra/httpd-ports.conf \
    && echo 'Include conf/extra/httpd-ports.conf' >> /usr/local/apache2/conf/httpd.conf

EXPOSE 8080

CMD ["httpd-foreground"]
