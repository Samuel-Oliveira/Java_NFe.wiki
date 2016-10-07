# **Carta De Correção Eletrônica**

Função para Gerar a Carta De Correção Eletrônica.
		
		try{
                                //Inicia As Configurações
                                //Para Mais informações: https://github.com/Samuel-Oliveira/Java_NFe/wiki/Configura%C3%A7%C3%B5es-Nfe
                                ConfiguracoesIniciaisNfe config = iniciaConfigurações();
				
				//Substitua os X pelo Chave
				String chave = "XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX";
				String id = "ID110110"+chave+"01";
				
				br.inf.portalfiscal.nfe.schema.envcce.TEnvEvento envEvento = new br.inf.portalfiscal.nfe.schema.envcce.TEnvEvento();
				envEvento.setVersao("1.00");
				envEvento.setIdLote("1");
				
				br.inf.portalfiscal.nfe.schema.envcce.TEvento evento = new br.inf.portalfiscal.nfe.schema.envcce.TEvento();
				evento.setVersao("1.00");
				
				br.inf.portalfiscal.nfe.schema.envcce.TEvento.InfEvento infEvento = new br.inf.portalfiscal.nfe.schema.envcce.TEvento.InfEvento();
				infEvento.setId(id);
				infEvento.setCOrgao("52");
				infEvento.setTpAmb(config.getAmbiente());
				//Substitua os X pelo CNPJ
				infEvento.setCNPJ("XXXXXXXXXXXXXXX");
				infEvento.setChNFe(chave);
				
				//Altere a Data
				infEvento.setDhEvento("2016-09-22T16:00:03-03:00");
				infEvento.setTpEvento("110110");
				infEvento.setNSeqEvento("1");
				infEvento.setVerEvento("1.00");
				
				br.inf.portalfiscal.nfe.schema.envcce.TEvento.InfEvento.DetEvento detEvento = new br.inf.portalfiscal.nfe.schema.envcce.TEvento.InfEvento.DetEvento();
				detEvento.setVersao("1.00");
				detEvento.setDescEvento("Carta de Correcao");
				
				//Informe a Correção
				detEvento.setXCorrecao("Correção de Alguma Coisa Na Nota Fiscal");
				detEvento.setXCondUso("A Carta de Correcao e disciplinada pelo paragrafo 1o-A do art. 7o do Convenio S/N, de 15 de dezembro de 1970 e pode ser utilizada para regularizacao de erro ocorrido na emissao de documento fiscal, desde que o erro nao esteja relacionado com: I - as variaveis que determinam o valor do imposto tais como: base de calculo, aliquota, diferenca de preco, quantidade, valor da operacao ou da prestacao; II - a correcao de dados cadastrais que implique mudanca do remetente ou do destinatario; III - a data de emissao ou de saida.");
				infEvento.setDetEvento(detEvento);
				evento.setInfEvento(infEvento);
				envEvento.getEvento().add(evento);
				
                                //Informe false para não fazer a validação do XML - Ganho De tempo.
				br.inf.portalfiscal.nfe.schema.envcce.TRetEnvEvento retorno =  Nfe.cce(envEvento,false);
				System.out.println("Status:" + retorno.getRetEvento().get(0).getInfEvento().getCStat());
				System.out.println("Motivo:" + retorno.getRetEvento().get(0).getInfEvento().getXMotivo());
				System.out.println("Data:" + retorno.getRetEvento().get(0).getInfEvento().getDhRegEvento());
				
				//Criação do ProcEventoNFe
				br.inf.portalfiscal.nfe.schema.envcce.TProcEvento procEvento = new br.inf.portalfiscal.nfe.schema.envcce.TProcEvento();
				procEvento.setEvento(evento);
				procEvento.setRetEvento(retorno.getRetEvento().get(0));
				procEvento.setVersao("1.00");
				
				String xmlProcEventoNfe = XmlUtil.objectToXml(procEvento);
				System.out.println(xmlProcEventoNfe);
				
		} catch (NfeException | JAXBException e) {
			System.out.println("Erro:" + e.getMessage());
		}