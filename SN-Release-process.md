This page contains instructions for how to perform an streamnative release.

## Making the release

The steps for releasing are as follows:
1. Create the release branch
2. Change path on the package.json
3. Create Release and tag
4. Publish binaries napi to release.
5. Publish source to npm of sn-pulsar-client 
6. How to use.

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

#### 3. Create Release and tag

Create `v1.X.X.X` releases and tags based on branch-1.x.x

https://github.com/streamnative/pulsar-client-node/releases/new


#### 4. Publish binaries napi to release. 

When the build is pushed to the Streamnative repo, a Github action job will run and build all the binary artifacts.

The build will be available at `https://github.com/streamnative/pulsar-client-node/actions`

Once the workflow is completed (ETA ~20 min), the artifacts will be available for download.

Record the id of the workflow as `WORKFLOW_ID`.

Download these binaries by following the steps below and uploading them to the release page.
```sh
# Generate token from here: https://github.com/settings/tokens
$ export GITHUB_TOKEN=${Your github token} 
$ mkdir binaries-fiels
# Download all binaries from the action artifacts.
$ python build-support/download-release-artifacts.py WORKFLOW_ID binaries-fiels
$ python "$(curl -fSL https://raw.githubusercontent.com/streamnative/pulsar-client-node/branch-release/build-support/upload-napi-release.py)" v1.X.X.X binaries-fiels

```

You should see these files on the release page page, like this:

<img width="1102" alt="image" src="https://user-images.githubusercontent.com/33416836/201858023-2bb8e644-23b5-4a4b-820e-09d82c317189.png">


#### 5. Publish source to npm of sn-pulsar-client 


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

#### 6. How to use.
```sh
npm install sn-pulsar-client@1.X.X.X
```
