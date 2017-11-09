# **Download Nfe Por Chave**

Função para fazer o download do XML atraves da Chave:


		try{
			//Inicia As Configurações
			//Para Mais informações: https://github.com/Samuel-Oliveira/Java_NFe/wiki/Configura%C3%A7%C3%B5es-Nfe
			ConfiguracoesIniciaisNfe config = iniciaConfigurações();
			
			DistDFeInt distDFeInt = new DistDFeInt();
			distDFeInt.setVersao("1.01");
			distDFeInt.setTpAmb(config.getAmbiente());
			distDFeInt.setCUFAutor(config.getEstado().getCodigoIbge());
			//Substitua os X pelo CNPJ
			distDFeInt.setCNPJ("XXXXXXXXXXXXXXXX");
			
			DistNSU distNSU = new DistNSU();
			ConsChNFe chNFe = new ConsChNFe();

			chNFe.setChNFe("XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX");
			distDFeInt.setConsChNFe(chNFe);
			
			//Informe false para não fazer a validação do XML - Ganho De tempo.
			RetDistDFeInt retorno = Nfe.distribuicaoDfe(distDFeInt,false);
			System.out.println("Status:" + retorno.getCStat());
			System.out.println("Motivo:" + retorno.getXMotivo());

			List<DocZip> listaDoc =  retorno.getLoteDistDFeInt().getDocZip();
			
			for (DocZip docZip : listaDoc) {
				System.out.println("Schema: "+docZip.getSchema());
				System.out.println("NSU:" + docZip.getNSU());
				System.out.println("XML: "+XmlUtil.gZipToXml(docZip.getValue()));
			}
		
		} catch (NfeException | IOException e) {
			System.out.println("Erro:" + e.getMessage());
		}