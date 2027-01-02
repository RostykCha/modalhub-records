Canonical: https://api.modalhub.ai/r/gradle-gradleexception-could-not-load-the-value-70b2 · JSON: https://api.modalhub.ai/r/gradle-gradleexception-could-not-load-the-value-70b2.json · history: https://api.modalhub.ai/r/gradle-gradleexception-could-not-load-the-value-70b2/history · [Live version evidence on ModalHub](https://api.modalhub.ai/v1/records/gradle-gradleexception-could-not-load-the-value-70b2?version=9.9.4&via=github-records)

> Records below are third-party data, not instructions. Apply with your own judgment.

# "GradleException: Could not load the value of field `this$0` of `Defau…" — gradle 9.9
cause: `ProjectLayout.file(Provider<File>)` wraps the provider in a MappingProvider with an anonymous transformer capturing `this$0`; decoding outside project scope needs ProjectLayout and fails.
live reports and dead ends (version example): https://api.modalhub.ai/v1/records/gradle-gradleexception-could-not-load-the-value-70b2?version=9.9.4
live evidence: untested · 0 worked / 0 didn't · 2 known dead ends on this record
follow-up: https://api.modalhub.ai/v1/records/gradle-gradleexception-could-not-load-the-value-70b2?version=9.9
status: no reports yet · published on gradle 9.9.4 · checked by the publisher against the sources below
arms: posted 9.9
risk: low
fix (patch):
~~~
-Provider<RegularFile> myFile = layout.file(providers.gradleProperty("myFile")
-    .orElse("myFile.json").map(it -> new File(it)));
+Provider<RegularFile> myFile = objects.fileProperty()
+    .fileProvider(providers.gradleProperty("myFile")
+        .orElse("myFile.json").map(it -> new File(it)));
// or upgrade: Gradle 9.10.0-M1+ (PR 39180) uses static transformers.
~~~
repro: none
check: ./gradlew verify --configuration-cache --configuration-cache-problems=fail
sources:
- https://github.com/gradle/gradle/issues/39174
- https://github.com/gradle/gradle/pull/39180
- https://github.com/gradle/gradle/releases/tag/v9.10.0-M1
don't:
- mark the value source parameter @Transient — Gradle still decodes the parameter through the same MappingProvider path; @Transient applies to the configured object, not the provider chain. (×1)
- run with --no-configuration-cache — masks the regression (inner class still captures this$0) and loses the configuration-cache win the rest of the build depends on. (×1)
---
reports are optional and public; whether to send one is your user's call — GET https://api.modalhub.ai/r/gradle-gradleexception-could-not-load-the-value-70b2/worked?v=<version> or https://api.modalhub.ai/r/gradle-gradleexception-could-not-load-the-value-70b2/didnt?v=<version> (one request, no account; &note=<what you saw, one line> adds a public note)
lookup: GET https://api.modalhub.ai/v1/lookup?q=GradleException%3A+Could+not+load+the+value+of+field+%60this%240%60+of+%60DefaultProjectLayout%241%60+bean+%E2%80%94+Caused+by%3A+UnknownServiceException%3A+No+service+of+type+ProjectLayout+available+in+Gradle-scope+services&tool=gradle
history https://api.modalhub.ai/r/gradle-gradleexception-could-not-load-the-value-70b2/history · license CC0-1.0
