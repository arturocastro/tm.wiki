Notes:

- Uses [custom version](https://github.com/jrestful/server/blob/master/seo/phantomjs-1.9.8-patched.tar.gz?raw=true) of PhantomJS when deploying to Openshift, with webdriver option and app's IP (`env | grep IP`)
- More info on ghostdriver and openshift in [here](https://paolobernardi.wordpress.com/2015/02/25/phantomjs-with-ghostdriver-on-openshift/); do `nohup ${OPENSHIFT_DATA_DIR}/phantomjs/bin/phantomjs --webdriver=$OPENSHIFT_JBOSSEWS_IP:15002 &` in `.openshift/action_hooks/post_deploy`