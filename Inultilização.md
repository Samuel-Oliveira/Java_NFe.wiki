# **Inultilização**

Função para Inutilizar faixa de números da Nfe.

     try{
		//Inicia As Configurações
		//Para Mais informações: https://github.com/Samuel-Oliveira/Java_NFe/wiki/Configura%C3%A7%C3%B5es-Nfe
		ConfiguracoesIniciaisNfe config = iniciaConfigurações();
		
		//Troque X Pelo Id 
		String id = "XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX";
		
		TInutNFe inutNFe = new TInutNFe();
		inutNFe.setVersao("3.10");
		
		InfInut infInut = new InfInut();
		infInut.setId(id);
		infInut.setTpAmb(config.getAmbiente());
		infInut.setXServ("INUTILIZAR");
		infInut.setCUF("52");
		infInut.setAno("16");
		
		//Toque X Pelo CNPJ
		infInut.setCNPJ("XXXXXXXXXXXXXXXXXXX");
		infInut.setMod("55");
		infInut.setSerie("1");
		
		//Troque x Pelo Numero da Nota
		infInut.setNNFIni("X");
		infInut.setNNFFin("X");
		
		infInut.setXJust("Teste na Inutilizacao da Nfe");
		inutNFe.setInfInut(infInut);
		
		//Informe false para não fazer a validação do XML - Ganho De tempo.
		TRetInutNFe retorno = Nfe.inutilizacao(inutNFe,false, ConstantesUtil.NFE);
		br.inf.portalfiscal.nfe.schema.retinutnfe.TRetInutNFe.InfInut infRetorno = retorno.getInfInut();
		System.out.println("Status:" + infRetorno.getCStat());
		System.out.println("Motivo:" + infRetorno.getXMotivo());
		System.out.println("Data:" + infRetorno.getDhRecbto());
	
	} catch (NfeException e) {
		System.out.println("Erro:" + e.getMessage());
	}