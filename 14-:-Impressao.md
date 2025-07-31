# **Impressão**

Para evitar conflito com bibliotecas internas, as bibliotecas de impressao estão como Provided. 
Entao caso não use jasper no seu projeto, para imprimir vc deve adicionar as libs:

        <dependency>
            <groupId>net.sf.jasperreports</groupId>
            <artifactId>jasperreports</artifactId>
            <version>6.20.6</version>
        </dependency>
        <dependency>
            <groupId>net.sf.jasperreports</groupId>
            <artifactId>jasperreports-fonts</artifactId>
            <version>6.20.6</version>
        </dependency>
        <dependency>
            <groupId>net.sourceforge.barbecue</groupId>
            <artifactId>barbecue</artifactId>
            <version>1.5-beta1</version>
        </dependency>
        <dependency>
            <groupId>com.google.zxing</groupId>
            <artifactId>core</artifactId>
            <version>3.2.1</version>
        </dependency>
        <dependency>
            <groupId>com.google.zxing</groupId>
            <artifactId>javase</artifactId>
            <version>3.2.1</version>
        </dependency>

### Exemplos de impressao Acesse: 
https://github.com/Samuel-Oliveira/Java_NFe/tree/master/src/test/java/br/com/swconsultoria/nfe/impressao