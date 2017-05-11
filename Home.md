來講一下最基本的使用方式

為了避免重複，所以這些設定檔不會放在每一個開發專案的Source Code裡頭

請大家把這個專案clone到用來存放所有開發專案的同層目錄裡，例如：C:\dev

<pre>
├── codestyle
├── qa-chatbot
</pre>

在各自的開發專案，這裡以qa-chatbot為例，在它的pom.xml裡寫：

                <plugin>
                    <groupId>org.apache.maven.plugins</groupId>
                    <artifactId>maven-checkstyle-plugin</artifactId>
                    <version>2.17</version>
                    <configuration>
                        <configLocation>../codestyle/mt_checks.xml</configLocation>
                        <excludes>**/test/**/*</excludes>
                    </configuration>
                </plugin>

用../codestyle/mt_checks.xml來參照到Checkstyle的檢查設定檔

至於在IDE裡，則是用codestyle所在路徑（ex：C:\dev\codestyle）當做匯入temaplte、formatter＆checks檔案的位置
