```patch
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
@@ -63,4 +63,5 @@
 		level if necessary. -->
 	<properties>
+		<maven.build.timestamp.format>yyyyMMddHHmm</maven.build.timestamp.format>
 		<project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
 		<targetJdk>1.7</targetJdk>
@@ -1264,13 +1265,12 @@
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
@@ -1301,9 +1301,9 @@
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