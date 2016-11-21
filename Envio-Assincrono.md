# **Envio Assincrono**

Exemplo de Como Ficaria o Envio Assíncrono com Consulta de recibo:

			TRetEnviNFe retorno = Nfe.enviarNfe(enviNFe, ConstantesUtil.NFE);
			if(!retorno.getCStat().equals("103")){
				throw new NfeException("Status:" + retorno.getCStat() + " - Motivo:" + retorno.getXMotivo());
			}
			
			String recibo = retorno.getInfRec().getNRec();
			
			TConsReciNFe consReciNFe = new TConsReciNFe();
			consReciNFe.setVersao(config.getVersaoNfe());
			consReciNFe.setTpAmb(config.getAmbiente());
			consReciNFe.setNRec(recibo);
			
			TRetConsReciNFe retornoNfe = new TRetConsReciNFe();
			while(true){
				retornoNfe = ConsultaRecibo.reciboNfe(consReciNFe, true); 
				if(retornoNfe.getCStat().equals("105")){
					System.out.println("Lote Em Processamento, vai tentar novamente apos 2 Segundo.");
					Thread.sleep(2000);
					continue;
				}else{
					break;
				}
			}
			
			if(!retornoNfe.getCStat().equals("104")){
				throw new NfeException("Status:" + retornoNfe.getCStat() + " - " + retornoNfe.getXMotivo());
			}
			
			System.out.println("Status: " + retornoNfe.getProtNFe().get(0).getInfProt().getCStat() + " - " + retornoNfe.getProtNFe().get(0).getInfProt().getXMotivo());
			System.out.println("Data: " + retornoNfe.getProtNFe().get(0).getInfProt().getDhRecbto());
			System.out.println("Protocolo: " + retornoNfe.getProtNFe().get(0).getInfProt().getNProt());
			
			System.out.println("XML Final: " + XmlUtil.criaNfeProc(enviNFe, retornoNfe.getProtNFe().get(0)));
