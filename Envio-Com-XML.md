Exemplo de envio com o arquivo XML:
	
		String caminhoXML = "";
		
		try {
			
			// Inicia As Configurações
			iniciaConfigurações();

			// Monta EnviNfe
			String xml = XmlUtil.leXml(caminhoXML);
			TEnviNFe enviNFe = XmlUtil.xmlToObject(xml, TEnviNFe.class);
			
			// Monta e Assina o XML
			enviNFe = Nfe.montaNfe(enviNFe , true);
			
			// Envia a Nfe para a Sefaz
			TRetEnviNFe retorno = Nfe.enviarNfe(enviNFe, ConstantesUtil.NFE);
			System.out.println("Status:" + retorno.getProtNFe().getInfProt().getCStat());
			System.out.println("Motivo:" + retorno.getProtNFe().getInfProt().getXMotivo());
			System.out.println("Data:" + retorno.getProtNFe().getInfProt().getDhRecbto());
			System.out.println("Protocolo:" + retorno.getProtNFe().getInfProt().getNProt());
			
			System.out.println(XmlUtil.criaNfeProc(enviNFe, retorno.getProtNFe()));
			
		} catch (NfeException | JAXBException e) {
			System.out.println("Erro:" + e.getMessage());
		}
		