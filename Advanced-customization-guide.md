The Advanced Customization Guide enables you to customize every aspect of the GlobaLeaks application features of the application like for example:
* tweaking every settings;
* adding additional text or features by raw edit of the application core.
This procedure is not immediate like modifying a single .html file because "GlobaLeaks Client" is a javascript application Optimized for use over Tor Hidden Service, through a "build process"; So it's suggested to follow this guide only to advanced GlobaLeaks users aware of the possible security risks of the procedure.

This is not the best way to customize Globaleaks.

For the safe way to do it please refer to the [Basic Customization Guide](https://github.com/globaleaks/GlobaLeaks/wiki/Basic-customization-guide).

The steps needed to accomplish the Advanced Customization Guide are the following:

# Advanced customization steps

1) [Setup Development Environment](https://github.com/globaleaks/GlobaLeaks/wiki/Setting-up-development-environment) (on development workstation)

2) Customize the GLClient source code (on development workstation)

3) Build your local GLClient (on development workstation)

3) Deploy the built GLClient (on production server)

# Development Environment

[Development environment](https://github.com/globaleaks/GlobaLeaks/wiki/Setting-up-development-environment) should be installed on a different serve and it's needed mostly to develop the template because it run GLBackend with GLClient running from sources.
That way you can iteractively modify it and hit Refresh on the browser, without having to go through the GLClient build process.
Then, when you are satisfied with your custom template developed, you can move to your production server and follow the "automatic build procedure" just to build it.

# Customize GLClient

Although not strictly necessary, it is highly recommended for customizing GLClient a development environment for both GLBackend and GLClient. 
By doing so you will be able to preview in real time your template (without having to build it) on your local system. The Sysadmin can provide to the Web Designer access to the template file via FTP/SFTP to facilitate customization workflow.

First you need to [Setup the GlobaLeaks Development Environment](https://github.com/globaleaks/GlobaLeaks/wiki/Setting-up-development-environment) with GlobaLeaks Client running from source code.

GLClient build process allows you to override any setting and style of the GLClient; to override a GLCLient file you simply need to:

1) create a directory for your customization (e.g., custom_glclient)
2) recreate GLClient directory tree down to the file you want to override (e.g., custom_glclient/dir/dir/file_to_customize
3) rebuild the glclient by executing: 'glclient-build -b /path/to/custom_glclient'
4) the glclient will be now available in GLClient/build directory

You will then by able to preview your template by running GLBackend with:

```
./bin/globaleaks -z -k9 -d -t -n -l DEBUG -C /path/to/GLClient/build
```

And then connecting to `127.0.0.1:8082`.

# Build GLClient

    glclient-build -b /path/to/custom_glclient [ -v tag ]

# Deploy GLClient

    glclient-build -d /path/to/custom_glclient_build

# Restore GLClient

    glclient-build -r