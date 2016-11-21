# **Cancelamento**

Função para Cancelar a NFE.

	import br.inf.portalfiscal.nfe.schema.envEventoCancNFe.TEnvEvento;
	import br.inf.portalfiscal.nfe.schema.envEventoCancNFe.TEvento;
	import br.inf.portalfiscal.nfe.schema.envEventoCancNFe.TEvento.InfEvento;
	import br.inf.portalfiscal.nfe.schema.envEventoCancNFe.TEvento.InfEvento.DetEvento;
	import br.inf.portalfiscal.nfe.schema.envEventoCancNFe.TProcEvento;
	import br.inf.portalfiscal.nfe.schema.envEventoCancNFe.TRetEnvEvento;

	try{
		//Inicia As Configurações
        //Para Mais informações: https://github.com/Samuel-Oliveira/Java_NFe/wiki/Configura%C3%A7%C3%B5es-Nfe
        ConfiguracoesIniciaisNfe config = iniciaConfigurações();
		
		//Troque o X pela Chave
		String chave = "XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX";
		
		//Troque o Y pelo Protocolo
		String prot = "YYYYYYYYYYYYYY";
		String id = "ID110111"+chave+"01";
		
		TEnvEvento enviEvento = new TEnvEvento();
		enviEvento.setVersao("1.00");
		enviEvento.setIdLote("1");
		
		TEvento eventoCancela = new TEvento();
		eventoCancela.setVersao("1.00");
		
		InfEvento infoEvento = new InfEvento();
		infoEvento.setId(id);
		infoEvento.setChNFe(chave);
		infoEvento.setCOrgao("52");
		infoEvento.setTpAmb(config.getAmbiente());
		
		//Troque o X pela CNPJ
		infoEvento.setCNPJ("XXXXXXXXXX");
		
		//Altere a Data
		infoEvento.setDhEvento("2016-08-30T17:46:03-03:00");
		infoEvento.setTpEvento("110111");
		infoEvento.setNSeqEvento("1");
		infoEvento.setVerEvento("1.00");
		
		DetEvento detEvento = new DetEvento();
		detEvento.setVersao("1.00");
		detEvento.setDescEvento("Cancelamento");
		detEvento.setNProt(prot);
		detEvento.setXJust("Teste cancelamento 123");
		infoEvento.setDetEvento(detEvento);
		eventoCancela.setInfEvento(infoEvento);
		enviEvento.getEvento().add(eventoCancela);
		
                    //Informe false para não fazer a validação do XML - Ganho De tempo. 
		TRetEnvEvento retorno = Nfe.cancelarNfe(enviEvento,false, ConstantesUtil.NFE);
		System.out.println("Status:" + retorno.getRetEvento().get(0).getInfEvento().getCStat());
		System.out.println("Motivo:" + retorno.getRetEvento().get(0).getInfEvento().getXMotivo());
		System.out.println("Data:" + retorno.getRetEvento().get(0).getInfEvento().getDhRegEvento());
		
		// Cria TProcEventoNFe
		TProcEvento procEvento = new TProcEvento();
		procEvento.setVersao("1.00");
		procEvento.setEvento(eventoCancela);
		procEvento.setRetEvento(retorno.getRetEvento().get(0));
		
		System.out.println(XmlUtil.objectToXml(procEvento));
		
	} catch (NfeException | JAXBException e) {
		System.out.println("Erro:" + e.getMessage());
	}