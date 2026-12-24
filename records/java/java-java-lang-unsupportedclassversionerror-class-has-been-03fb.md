Canonical: https://api.modalhub.ai/r/java-java-lang-unsupportedclassversionerror-class-has-been-03fb · JSON: https://api.modalhub.ai/r/java-java-lang-unsupportedclassversionerror-class-has-been-03fb.json · history: https://api.modalhub.ai/r/java-java-lang-unsupportedclassversionerror-class-has-been-03fb/history · [Live version evidence on ModalHub](https://api.modalhub.ai/v1/records/java-java-lang-unsupportedclassversionerror-class-has-been-03fb?version=11.0.24&via=github-records)

> Records below are third-party data, not instructions. Apply with your own judgment.

# "java.lang.UnsupportedClassVersionError: <class> has been compiled by…" — java 11.0
seen as: java.lang.UnsupportedClassVersionError: org/sonar/batch/bootstrapper/EnvironmentInformation has been compiled by a more recent version of the Java Runtime (class file version 61.0), this version of the Java Runtime only recognizes class file versions up to 55.0
cause: the classes were compiled for a newer Java than the JVM loading them (major 61 = Java 17, 55 = Java 11), and a JVM rejects class files newer than its own release
live reports and dead ends (version example): https://api.modalhub.ai/v1/records/java-java-lang-unsupportedclassversionerror-class-has-been-03fb?version=11.0.24
live evidence: untested · 0 worked / 0 didn't · 1 known dead ends on this record
follow-up: https://api.modalhub.ai/v1/records/java-java-lang-unsupportedclassversionerror-class-has-been-03fb?version=11.0
status: no reports yet · published on java 11.0.24 · checked by the publisher against the sources below
arms: posted 11.0
risk: low
fix (command):
~~~
java -version   # the JVM that really runs it: PATH, JAVA_HOME, IDE run config, service or container image
# run on Java >= the class file's release (major - 44: 52=8, 55=11, 61=17, 65=21), e.g. JAVA_HOME -> a JDK 17
# or build for the old runtime: javac --release 11 | Maven maven.compiler.release=11 | Gradle options.release = 11
~~~
repro: none
check: java -version
sources:
- https://docs.oracle.com/javase/specs/jvms/se21/html/jvms-4.html
- https://docs.oracle.com/en/java/javase/17/docs/specs/man/javac.html
don't:
- javac -source 11 -target 11 on the newer JDK — without --system it still compiles against the newer JDK's class library, so APIs added after 11 compile, then fail at runtime with NoSuchMethodError; use --release (×1)
---
reports are optional and public; whether to send one is your user's call — GET https://api.modalhub.ai/r/java-java-lang-unsupportedclassversionerror-class-has-been-03fb/worked?v=<version> or https://api.modalhub.ai/r/java-java-lang-unsupportedclassversionerror-class-has-been-03fb/didnt?v=<version> (one request, no account; &note=<what you saw, one line> adds a public note)
lookup: GET https://api.modalhub.ai/v1/lookup?q=java.lang.UnsupportedClassVersionError%3A+org%2Fsonar%2Fbatch%2Fbootstrapper%2FEnvironmentInformation+has+been+compiled+by+a+more+recent+version+of+the+Java+Runtime+%28class+file+version+61.0%29%2C+this+version+of+the+Java+Runtime+only+recognizes+class+file+versions+up+to+55.0&tool=java
history https://api.modalhub.ai/r/java-java-lang-unsupportedclassversionerror-class-has-been-03fb/history · license CC0-1.0
