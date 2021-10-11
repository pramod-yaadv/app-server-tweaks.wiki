## Wildfly data source configuration

`<datasource jndi-name="java:/jdbc/dsname" pool-name="dsname" enabled="true" 
    use-java-context="true" use-ccm="true" statistics-enabled="true">`

                    `<connection-url>jdbc:mysql://localhost:3306/mydb</connection-url>`

                    `<connection-property name="zeroDateTimeBehavior">`
                        `CONVERT_TO_NULL`
                    `</connection-property>`

                    `<connection-property name="autoReconnect">`
                        `true`
                    `</connection-property>`

                    `<driver>mysql</driver>`

                    `<pool>`
                        `<min-pool-size>10</min-pool-size>`
                        `<max-pool-size>1000</max-pool-size>`
                        `<prefill>true</prefill>`
                    `</pool>`

                    `<security>`
                        `<user-name>user</user-name>`
                        `<password>password</password>`
                    `</security>`

                    `<validation>`
			`<valid-connection-checker class-name="org.jboss.jca.adapters.jdbc.extensions.mysql.MySQLValidConnectionChecker"/>`
                        `<check-valid-connection-sql>select 1</check-valid-connection-sql>`
                        `<validate-on-match>true</validate-on-match>`
                        `<background-validation>true</background-validation>`
                        `<background-validation-millis>120000</background-validation-millis>`
                        `<exception-sorter class-name="org.jboss.jca.adapters.jdbc.extensions.mysql.MySQLExceptionSorter"/>`
                    `</validation>`

                    `<timeout>`
                        `<set-tx-query-timeout>true</set-tx-query-timeout>`
                        `<blocking-timeout-millis>60000</blocking-timeout-millis>`
                        `<idle-timeout-minutes>1</idle-timeout-minutes>`
                        `<query-timeout>100</query-timeout>`
                        `<use-try-lock>100</use-try-lock>`
                        `<allocation-retry>2</allocation-retry>`
                        `<allocation-retry-wait-millis>6000</allocation-retry-wait-millis>`
                    `</timeout>`

                    `<statement>`
                        `<prepared-statement-cache-size>5</prepared-statement-cache-size>`
                        `<share-prepared-statements>false</share-prepared-statements>`
                    `</statement>`

`</datasource>`

## Ref. 
1. https://access.redhat.com/solutions/309913
2. http://federicovarela.blogspot.com/2008/01/isolation-level-en-hibernate.html
3. https://access.redhat.com/solutions/309913#:~:text=To%20enable%20the%20cached%20connection,ccm%3D%22true%22%20explicitly.&text=Verify%20that%20%3Ccached%2Dconnection%2D,set%20debug%3D%22true%22%20.