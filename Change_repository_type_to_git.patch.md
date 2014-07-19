```patch
diff --git a/pom.xml b/pom.xml
index d58fce3..0870d30 100644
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
@@ -72,6 +72,7 @@
 		<org.postgresql.version>9.1-901.jdbc4</org.postgresql.version>
 		<org.infinispan.version>5.2.7.Final</org.infinispan.version>
 		<lucene.version>4.5.1</lucene.version>
+		<maven.build.timestamp.format>yyyyMMddHHmm</maven.build.timestamp.format>
 
 	    <!-- properties for testing and Q&A -->
 	    <!-- by default no tests are executed so far (April 2011). Use appropriate profiles and properties on the command line -->
@@ -1222,13 +1223,12 @@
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
@@ -1259,9 +1259,9 @@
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