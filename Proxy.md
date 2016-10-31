# **Proxy**

Para Habilitar o Proxy, ao iniciar as configurações Adicione as Seguintes Linhas:

	public static ConfiguracoesIniciaisNfe iniciaConfigurações() throws NfeException {
		// Certificado Arquivo, Parametros: -Caminho Certificado, - Senha
		Certificado certificado = CertificadoUtil.certificadoPfx("c:/certificado/certificado.pfx", "123456");

		ConfiguracoesIniciaisNfe config = ConfiguracoesIniciaisNfe.iniciaConfiguracoes("52", "2",
				certificado, "C:\\SRA\\Nfe\\Schemas", "3.10");

		String ip = "192.168.0.1";
		String porta = "3128";
		String usuario = "";
		String senha = "";

		config.setProxy(ip, porta, usuario , senha);

		return config;
	}