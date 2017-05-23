# **Consulta Cadastro**

Função para Consultar o Cadastro do Contribuinte na Sefaz.

		try{
			//Inicia As Configurações
			//Para Mais informações: https://github.com/Samuel-Oliveira/Java_NFe/wiki/Configura%C3%A7%C3%B5es-Nfe
			ConfiguracoesIniciaisNfe config = iniciaConfigurações();

			TConsCad consCad = new TConsCad();
			consCad.setVersao("2.00");

			InfCons infCons = new InfCons();
			infCons.setCNPJ("XXXXXXXXXXXXXX");
			// infCons.setCPF("XXXXXXXXXXX"); Caso Seja CPF
			infCons.setXServ("CONS-CAD");
			infCons.setUF(TUfCons.valueOf(config.getEstado().toString()));

			consCad.setInfCons(infCons);

			TRetConsCad retorno = Nfe.consultaCadastro(consCad, true);
			
			if(retorno.getInfCons().getCStat().equals("111")){
				System.out.println("Razão Social: "+retorno.getInfCons().getInfCad().get(0).getXNome());
				System.out.println("Cnpj:"+retorno.getInfCons().getInfCad().get(0).getCNPJ());
				System.out.println("Ie:"+retorno.getInfCons().getInfCad().get(0).getIE());
			}else{
				System.err.println(retorno.getInfCons().getCStat()+" - " +retorno.getInfCons().getXMotivo());
			}


		} catch (NfeException e) {
			System.out.println(e.getMessage());
		}