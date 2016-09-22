# **Configurações NFe**

Para executar qualquer função NFe, deve-se inicializar as Configuração.
Recomendo a Criação de uma Classe Util, com metódo Static para ser executado em todo projeto.

        // Carrega Lista De Certificado da Maquina
        List<Certificado> listaCertificados = CertificadoUtil.listaCertificados();

        //Inicia As Configurações             
        ConfiguracoesIniciaisNfe.iniciaConfiguracoes("52", "2", listaCertificados.get(0).getNome(),
            "c:/sra/nfe/Config/NFeCacerts", "c:/sra/nfe/schemas" ,"3.10");

### Para Iniciar as Configurações utilize os Parametros:
- Código da UF 
- Ambiente (1 - Produção, 2 - Homologação) 
- Alias do certificado 
- Localização do arquivo Cacert 
- Pasta onde se encontra os Schemas XSD
- Versão da NFE.
