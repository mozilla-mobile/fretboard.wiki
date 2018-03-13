# What is this project about?

Switchboard is a service we use to segment Firefox for Android users for A/B testing or staged rollout of features.

An experiment can be enabled for a specified percentage of users and limited to release channels, app versions, languages, countries (locale), device names and device manufacturers. An experiment can contain additional metadata to "configure" the experiment. This can be used to change parameters of an experiment without needing to ship a new app version. Which experiments a user is enrolled in is reported to our telemetry systems via the core ping.

The existing code in Firefox for Android lives [here](https://dxr.mozilla.org/mozilla-central/source/mobile/android/base/java/org/mozilla/gecko/switchboard).

We started with [KeepSafe's Switchboard library](https://github.com/KeepSafe/Switchboard) and server component but since then the code and architecture has changed significantly. The original implementation used a special [switchboard server](https://github.com/mozilla-services/switchboard-server) that did decides which experiments a client is part of and then just returns a simplified list for the client to consume. This required the client to send data (including a unique id) to the server. To avoid this and make the administration of experiments simpler we moved to using Kinto as storage and server of the experiment configuration. Now clients load the whole configuration and decide independently what experiments they are enrolled it.

Because of the changed behavior and implementation we do not only want to extract the code - but also re-write it (in Kotlin). This new implementation will be called _fretboard_.

# Architecture summary

* The experiment configuration is stored in [Kinto](http://kinto.readthedocs.io/en/stable/) (a generic JSON document store) and served from a CDN. The configuration for Firefox for Android [looks like this](https://firefox.settings.services.mozilla.com/v1/buckets/fennec/collections/experiments/records).

* The client regularly loads the configuration (or diffs, see Kinto API) and stores it locally.

* Based on a UUID (for bucketing the client) and using the experiment filters the client decide which experiments it is part of.

* The experiment configuration can be modified using the Kinto web admin (VPN + account whitelisting required)

* In the application code we can decide to only run specific parts of the code if the client is part of an experiment.

# Goals

* ✅ Implement a generic client library in Kotlin (See issue list)
* ✅ Write unit tests covering the functionality of the library
* ✅ Integrate new library into Focus/Klar for Android

# Preparation

To prepare for the project and understand the problem space for writing your project proposal you can  (but do not need to): 

* Familiarize with Kinto and its API: http://docs.kinto-storage.org/en/stable/

* Learn Kotlin and write code: https://kotlinlang.org/

* Understand how to create, build and use an Android library: https://developer.android.com/studio/projects/android-library.html

# Questions?

Ping me (sebastian) on IRC (irc.mozilla.org) or via mail skaspari@mozilla.com