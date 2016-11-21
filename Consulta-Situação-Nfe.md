# **Situação Nfe**
Função para consultar a Situação da NFe na Sefaz.

       import br.inf.portalfiscal.nfe.schema.conssitnfe.TConsSitNFe;
       import br.inf.portalfiscal.nfe.schema.retconssitnfe.TRetConsSitNFe;
       try {
			//Inicia As Configurações
			//Para Mais informações: https://github.com/Samuel-Oliveira/Java_NFe/wiki/Configura%C3%A7%C3%B5es-Nfe
			ConfiguracoesIniciaisNfe config = iniciaConfigurações();
	
			TConsSitNFe consSitNFe = new TConsSitNFe();
			consSitNFe.setVersao(config.getVersaoNfe());
			consSitNFe.setTpAmb(config.getAmbiente());
			consSitNFe.setXServ("CONSULTAR");
            //Substitua os X Pela Chave que deseja Consultar
			consSitNFe.setChNFe("XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX");

			//Informe false para não fazer a validação do XML - Ganho De tempo.	
			TRetConsSitNFe retorno = Nfe.consultaXml(consSitNFe,false,ConstantesUtil.NFE);
			System.out.println("Status:" + retorno.getCStat());
			System.out.println("Motivo:" + retorno.getXMotivo());
			System.out.println("Data:" + retorno.getProtNFe().getInfProt().getDhRecbto());
			
			//Transforma O ProtNfe do Retorno em XML
			String xmlProtNfe = XmlUtil.objectToXml(retorno.getProtNFe());
			System.out.println(xmlProtNfe);
		
		} catch (NfeException | JAXBException e) {
			System.out.println("Erro:" + e.getMessage());
		}

### Deve-se iniciar as Configurações utilizando o Método explicado em -> https://github.com/Samuel-Oliveira/Java_NFe/wiki/Tutorial-Configura%C3%A7%C3%B5es-Nfe