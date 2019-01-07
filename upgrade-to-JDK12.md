* upgrade maven-plugin-plugin to 3.6.0 pom.xml of fmpp

* package sun.security.jgss

>
[ERROR] /Users/twj/code/drill-ant/exec/java-exec/src/test/java/org/apache/drill/exec/server/rest/spnego/TestSpnegoAuthentication.java:[52,19] error: package sun.security.jgss is not visible
  (package sun.security.jgss is declared in module java.security.jgss, which does not export it to the unnamed module)
[ERROR] /Users/twj/code/drill-ant/exec/java-exec/src/test/java/org/apache/drill/exec/server/rest/spnego/TestDrillSpnegoAuthenticator.java:[52,19] error: package sun.security.jgss is not visible
  (package sun.security.jgss is declared in module java.security.jgss, which does not export it to the unnamed module)
[ERROR] /Users/twj/code/drill-ant/exec/java-exec/src/test/java/org/apache/drill/exec/server/rest/spnego/TestSpnegoAuthentication.java:[80,16] error: package sun.security.krb5 is not visible
  (package sun.security.krb5 is declared in module java.security.jgss, which does not export it to the unnamed module)
[ERROR] /Users/twj/code/drill-ant/exec/java-exec/src/test/java/org/apache/drill/exec/server/rest/spnego/TestDrillSpnegoAuthenticator.java:[89,16] error: package sun.security.krb5 is not visible
  (package sun.security.krb5 is declared in module java.security.jgss, which does not export it to the unnamed module)
[ERROR] /Users/twj/code/drill-ant/exec/java-exec/src/test/java/org/apache/drill/exec/server/rest/spnego/TestSpnegoConfig.java:[65,16] error: package sun.security.krb5 is not visible
  (package sun.security.krb5 is declared in module java.security.jgss, which does not export it to the unnamed module)
[ERROR] /Users/twj/code/drill-ant/exec/java-exec/src/test/java/org/apache/drill/exec/rpc/user/security/TestUserBitKerberos.java:[86,16] error: package sun.security.krb5 is not visible
  (package sun.security.krb5 is declared in module java.security.jgss, which does not export it to the unnamed module)
[ERROR] /Users/twj/code/drill-ant/exec/java-exec/src/test/java/org/apache/drill/exec/rpc/data/TestBitBitKerberos.java:[121,16] error: package sun.security.krb5 is not visible
  (package sun.security.krb5 is declared in module java.security.jgss, which does not export it to the unnamed module)
[ERROR] /Users/twj/code/drill-ant/exec/java-exec/src/test/java/org/apache/drill/exec/rpc/user/security/TestUserBitKerberosEncryption.java:[93,16] error: package sun.security.krb5 is not visible
  (package sun.security.krb5 is declared in module java.security.jgss, which does not export it to the unnamed module)

