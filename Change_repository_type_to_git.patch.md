```patch
commit bcb4255b6526df53c433d02e103df8ea1055a1fb
Author: Klemens Schölhorn <klemens@schoelhorn.eu>
Date:   Thu Mar 13 17:47:34 2014 +0100

    Change repository type to git for automatic build number generation

    OpenOLAT now uses buildnumber-maven-plugin to generate a build-number based on the
    current repository id. Because we are using a converted hg repository, we have
    to change that to use our git repo, otherwise the plugin complains, that it cannot
    find the specified hg repository.

diff --git a/pom.xml b/pom.xml
index 82cf460..b88fd68 100644
--- a/pom.xml
+++ b/pom.xml
@@ -46,9 +46,9 @@
 		<url>http://jira.openolat.org</url>
 	</issueManagement>
 	<scm>
-		<connection>scm:hg:http://hg.openolat.org</connection>
-		<developerConnection>scm:hg:http://hg.openolat.org</developerConnection>
-		<url>http://hg.openolat.org</url>
+		<connection>scm:git:https://github.com/klemens/openolat.git</connection>
+		<developerConnection>scm:git:https://github.com/klemens/openolat.git</developerConnection>
+		<url>https://github.com/klemens/openolat</url>
 	</scm>
 	<mailingLists>
 		<mailingList>
@@ -1327,13 +1327,12 @@
 					<execution>
 						<phase>validate</phase>
 						<goals>
-							<goal>hgchangeset</goal>
+							<goal>create</goal>
 						</goals>
 					</execution>
 				</executions>
 				<configuration>
-					<doCheck>true</doCheck>
-					<doUpdate>true</doUpdate>
+					<shortRevisionLength>7</shortRevisionLength>
 				</configuration>
 			</plugin>
 		</plugins>
@@ -1364,9 +1363,9 @@
 								<addDefaultImplementationEntries>true</addDefaultImplementationEntries>
 							</manifest>
 							<manifestEntries>
-								<Build-Change-Set>${changeSet}</Build-Change-Set>
+								<Build-Change-Set>${maven.build.timestamp}</Build-Change-Set>
 								<Build-Change-Set-Date>${changeSetDate}</Build-Change-Set-Date>
-								<Build-Revision-Number>${revisionNumber}</Build-Revision-Number>
+								<Build-Revision-Number>${buildNumber}</Build-Revision-Number>
 								<Implementation-Build>${buildNumber}</Implementation-Build>
 							</manifestEntries>
 						</archive>

```