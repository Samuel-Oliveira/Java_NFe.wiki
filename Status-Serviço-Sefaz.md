# **Status de Serviço**

Função para consultar o Status de Serviço Da Sefaz.

       try {
			//Inicia As Configurações
			//Para Mais informações: https://github.com/Samuel-Oliveira/Java_NFe/wiki/Configura%C3%A7%C3%B5es-Nfe
			ConfiguracoesIniciaisNfe config = iniciaConfigurações();

			TConsStatServ consStatServ = new TConsStatServ();
			consStatServ.setTpAmb(config.getAmbiente());
			consStatServ.setCUF(config.getEstado().getCodigoIbge());
			consStatServ.setVersao(config.getVersaoNfe());
			consStatServ.setXServ("STATUS");

			//Informe false para não fazer a validação do XML - Ganho De tempo.
			TRetConsStatServ retorno = Nfe.statusServico(consStatServ,false, ConstantesUtil.NFE);
			System.out.println("Status:" + retorno.getCStat());
			System.out.println("Motivo:" + retorno.getXMotivo());
			System.out.println("Data:" + retorno.getDhRecbto());
			
		} catch (NfeException e) {
			System.out.println("Erro:" + e.getMessage());
		}

### Deve-se iniciar as Configurações utilizando o Método explicado em -> https://github.com/Samuel-Oliveira/Java_NFe/wiki/Tutorial-Configura%C3%A7%C3%B5es-Nfe