1. Add a new sub-domain using the cpanel

2. Create a new wordpress site for that sub-domain

3. Serve wordpress using the server url (rather than the domain name)
   * Follow steps in https://www.siteground.com/kb/how_to_build_a_wordpress_site_using_the_server_url/

   * SSH to the site and point the testsite directory to public_html
        ```
        mv publish_html to public_html1
        ln -s testsite/ public_html
        ```
