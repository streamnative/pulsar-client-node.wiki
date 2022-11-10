This page contains instructions for how to perform an sn release.

## Making the release

The steps for releasing are as follows:
1. Create Release branch
2. Create the release branch
3. Update package version and tag
4. Sign and stage the artifacts
5. Move master branch to next version
6. Write release notes
7. Run the vote
8. Promote the release
9. Update release notes
10. Announce the release

#### 1. Create the release branch

```sh
$ git clone git@github.com:streamnative/pulsar-client-node.git
$ cd pulsar-client-node
$ git checkout -b branch-1.X.X origin/master
```

#### 2. Change path on the package.json
You need to point the relevant path to the streamnative repository

```sh
git checkout branch-1.X.X
```

Change package.json file:
``` diff
--- a/package.json
+++ b/package.json
@@ -1,5 +1,5 @@
 {
-  "name": "pulsar-client",
+  "name": "sn-pulsar-client",
-  "version": "1.8.0-rc.0",
-  "version": "1.X.X.X",
   "description": "Pulsar Node.js client",
   "main": "index.js",
@@ -23,7 +23,7 @@
   },
   "repository": {
     "type": "git",
-    "url": "https://github.com/apache/pulsar-client-node.git"
+    "url": "https://github.com/streamnative/pulsar-client-node.git"
   },
   "homepage": "https://pulsar.apache.org/docs/en/client-libraries-node",
   "author": "Apache Software Foundation",
@@ -61,8 +61,8 @@
   "binary": {
     "module_name": "Pulsar",
     "module_path": "./lib/binding/",
-    "host": "https://dist.apache.org/repos/dist/release/pulsar/pulsar-client-node/",
-    "remote_path": "pulsar-client-node-{version}",
+    "host": "https://github.com/streamnative/pulsar-client-node/releases/download/",
+    "remote_path": "v{version}",
     "package_name": "napi-{platform}-{libc}-{arch}.tar.gz"
   },

```

Commit this change.
```
$ git add .
$ git commit -m 'Release v1.X.X.X'
$ git push origin branch-1.X.X
```

#### 2. Create Release and tag

Create `v1.X.X` releases and tags based on branch-1.x.x

https://github.com/streamnative/pulsar-client-node/releases/new


#### 3. Wait for the CI to end

When CI ends, you can see the binaries on the release page. Like this:

<img width="1508" alt="image" src="https://user-images.githubusercontent.com/33416836/201074778-7a292f94-db49-4828-91e5-b49a24355081.png">

#### 4. Publish source to npm of sn-pulsar-client 


```sh
# Create or verify a user account in the npm registry
$ npm adduser

Username: foobar
Password: ********
Email: (this IS public) foobar@streamnative.io

# Publish the package to the npm registry
$ npm publish

# If you don't have permission to publish `sn-pulsar-client` to the npm registry,
# ask other committers(@shibd, @guangning) to grant that permission.
```


