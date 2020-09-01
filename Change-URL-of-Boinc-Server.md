## URL Configuration

The `config.xml` file contains the url configuration of Boinc server. To change the master url, add your customization at
```
<master_url>${url_base}/</master_url>
```
To ensure successful file download at client side, make sure the download url is `master_url/download`.

## Apache Server Root Directory Permission

If you set master url as `url_base`, you will encounter permission issue when accessing the master url:
```
Forbidden
You don't have permission to access / on this server.
Apache/2.4.25 (Debian) Server at ${some_ip} Port 80
```

So we need to add permission.

Follow the configuration format of `cosmohome.httpd.conf` at https://github.com/marius311/cosmohome. Rename it as `scienterprise.httpd.conf`, also change variables related to project name in the file.

Copy `config.xml` and `scienterprise.httpd.conf` into the container by adding the following line in `./images/makeproject/Dockerfile`,
```
COPY --chown=1000 config.xml scienterprise.httpd.conf $PROJECT_ROOT/
```