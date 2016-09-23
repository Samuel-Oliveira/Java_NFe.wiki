# **Status de Serviço**

Função para consultar o Status de Serviço Da Sefaz.

       try {
            //Inicia As Configurações
            //Inicia As Configurações
			ConfiguracoesIniciaisNfe config = ConfiguracoesIniciaisNfe.iniciaConfiguracoes("52", "2",  CertificadoUtil.listaCertificados().get(0).getNome(), "C:\\SRA\\Nfe\\Schemas", "3.10");

			TConsStatServ consStatServ = new TConsStatServ();
			consStatServ.setTpAmb(config.getAmbiente());
			consStatServ.setCUF(config.getUf());
			consStatServ.setVersao(config.getVersaoNfe());
			consStatServ.setXServ("STATUS");

			TRetConsStatServ retorno = Nfe.statusServico(consStatServ);
			System.out.println("Status:" + retorno.getCStat());
			System.out.println("Motivo:" + retorno.getXMotivo());
			System.out.println("Data:" + retorno.getDhRecbto());
			
		} catch (NfeException e) {
			System.out.println("Erro:" + e.getMessage());
		}

### Deve-se iniciar as Configurações utilizando o Método explicado em -> https://github.com/Samuel-Oliveira/Java_NFe/wiki/Tutorial-Configura%C3%A7%C3%B5es-Nfe