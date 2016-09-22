# **Status de Serviço**

Função para consultar o Status de Serviço Da Sefaz.

       try {
            // Carrega Lista De Certificado da Maquina
	        List<Certificado> listaCertificados = CertificadoUtil.listaCertificados();
            
            //Inicia As Configurações             
		    ConfiguracoesIniciaisNfe.iniciaConfiguracoes("52", "2", listaCertificados.get(0).getNome(),
				"c:/sra/nfe/Config/NFeCacerts", "c:/sra/nfe/schemas" ,"3.10");
			ConfiguracoesIniciaisNfe config = ConfiguracoesIniciaisNfe.getInstance();

			TConsStatServ consStatServ = new TConsStatServ();
			consStatServ.setTpAmb(config.getAmbiente());
			consStatServ.setCUF(config.getUf());
			consStatServ.setVersao("3.10");
			consStatServ.setXServ("STATUS");

			TRetConsStatServ retorno = Nfe.statusServico(consStatServ);
			System.out.println("Status:" + retorno.getCStat());
			System.out.println("Motivo:" + retorno.getXMotivo());
			System.out.println("Data:" + retorno.getDhRecbto());
			
		} catch (NfeException e) {
			System.out.println("Erro:" + e.getMessage());
		}

### Para Iniciar as Configurações utilize os Parametros:
- Codigo da UF 
- Ambiente (1 - Produção, 2 - Homologação) 
- Alias do certificado 
- Localização do arquivo Cacert 
- Pasta onde se encontra os Schemas XSD
- Versão da NFE.