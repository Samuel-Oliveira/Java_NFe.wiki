# **Inultilização**

Função para Inutilizar faixa de números da Nfe.

     try{
		//Inicia As Configurações
		ConfiguracoesIniciaisNfe config = ConfiguracoesIniciaisNfe.iniciaConfiguracoes("52", "2",  CertificadoUtil.listaCertificados().get(0).getNome(), "C:\\SRA\\Nfe\\Schemas","3.10");
		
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
		
		TRetInutNFe retorno = Nfe.inutilizacao(inutNFe);
		br.inf.portalfiscal.nfe.schema.retinutnfe.TRetInutNFe.InfInut infRetorno = retorno.getInfInut();
		System.out.println("Status:" + infRetorno.getCStat());
		System.out.println("Motivo:" + infRetorno.getXMotivo());
		System.out.println("Data:" + infRetorno.getDhRecbto());
	
	} catch (NfeException e) {
		System.out.println("Erro:" + e.getMessage());
	}