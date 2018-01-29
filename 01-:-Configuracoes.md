# **Configurações**

Para executar qualquer função NFe/NFce, deve-se inicializar as Configuração.

## Certificado Digital do Repositorio Do Windows A1 e A3:

        public static ConfiguracoesIniciaisNfe iniciaConfigurações() throws NfeException {
		// Certificado Windows
		Certificado certificado = CertificadoUtil.listaCertificadosWindows().get(aliasCertificado);
			
		return ConfiguracoesIniciaisNfe.iniciaConfiguracoes(Estados.GO , ConstantesUtil.AMBIENTE.HOMOLOGACAO,
				certificado, "C:\\SRA\\Nfe\\Schemas");
	}

## Certificado Digital por Arquivo .pfx

	public static ConfiguracoesIniciaisNfe iniciaConfigurações() throws NfeException {
		// Certificado Arquivo, Parametros: -Caminho Certificado, - Senha
		Certificado certificado = CertificadoUtil.certificadoPfx("c:/certificado/certificado.pfx", "123456");

		return ConfiguracoesIniciaisNfe.iniciaConfiguracoes(Estados.GO , ConstantesUtil.AMBIENTE.HOMOLOGACAO,
				certificado, "C:\\SRA\\Nfe\\Schemas");
	}


### Para Iniciar as Configurações utilize os Parametros:
- Código da UF 
- Ambiente (1 - Produção, 2 - Homologação) 
- Certificado
- Caminho da pasta que se encontra os Schemas Xsd