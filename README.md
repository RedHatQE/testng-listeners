# TestNG Listeners

Contains a couple of helpful listeners for [TestNG](http://testng.org/).  

* **GnomeTestNGListener** : produces screenshots of GNOME apps when a test fails
* **TestNGListener** : logs TestNG events such as test start/end/skip etc. to stdout using java.util.logging
* **SkipTestNGListener** : allows you to annotate your test methods or 
classes using @SkipIf annotation to get skipped by TestNG based on 
values of system property.

Note: **BugzillaTestNGListener** used to be advertised here, but it has
never lived in this repository — it ships in the separate
`com.redhat.qe:bugzilla-testng` artifact (and is no longer a transitive
dependency since the tcms-testng decoupling in 1.0.7).

Also contains TestNGReportHandler, which is a handler for java.util.logging, that writes HTML to the TestNG Report log.
