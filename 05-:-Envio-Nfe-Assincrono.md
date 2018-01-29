# **Envio Assincrono**

Exemplo de Envio Assíncrono com Consulta de recibo:

    import br.com.samuelweb.nfe.Nfe;
    import br.com.samuelweb.nfe.dom.Enum.StatusEnum;
    import br.com.samuelweb.nfe.exception.NfeException;
    import br.com.samuelweb.nfe.util.ConstantesUtil;
    import br.com.samuelweb.nfe.util.XmlUtil;
    import br.inf.portalfiscal.nfe.schema_4.enviNFe.TRetEnviNFe;
    import br.inf.portalfiscal.nfe.schema_4.retConsReciNFe.TRetConsReciNFe;
    import javax.xml.bind.JAXBException;
    
    /**
     * @author Samuel Oliveira
     *
     */
    public class EnvioNfeAssincronoTeste {
    
        public static void main(String[] args) {

        try {
                ... 
                // Faça a Montagem da Nfe normalmente. Exemplo: https://github.com/Samuel-Oliveira/Java_NFe/wiki/4-:-Envio-Nfe-Sincrono

                enviNFe = Nfe.montaNfe(enviNFe, true);
    
                // Envia a Nfe para a Sefaz
                TRetEnviNFe retorno = Nfe.enviarNfe(enviNFe, ConstantesUtil.NFE);
    
                if (!retorno.getCStat().equals(StatusEnum.LOTE_RECEBIDO.getCodigo())) {
                    throw new NfeException("Status:" + retorno.getCStat() + " - Motivo:" + retorno.getXMotivo());
                }
    
                String recibo = retorno.getInfRec().getNRec();
    
                TRetConsReciNFe retornoNfe;
                while (true) {
                    retornoNfe = Nfe.consultaRecibo(recibo, ConstantesUtil.NFE);
                    if (retornoNfe.getCStat().equals(StatusEnum.LOTE_EM_PROCESSAMENTO.getCodigo())) {
                        System.out.println("Lote Em Processamento, vai tentar novamente apos 2 Segundo.");
                        Thread.sleep(2000);
                        continue;
                    } else {
                        break;
                    }
                }
    
                if (!retornoNfe.getCStat().equals(StatusEnum.LOTE_PROCESSADO.getCodigo())) {
                    throw new NfeException("Status:" + retornoNfe.getCStat() + " - " + retornoNfe.getXMotivo());
                }
                if (!retornoNfe.getProtNFe().get(0).getInfProt().getCStat().equals(StatusEnum.AUTORIZADO.getCodigo())) {
                    throw new NfeException("Status:" + retornoNfe.getProtNFe().get(0).getInfProt().getCStat() + " - " + retornoNfe.getProtNFe().get(0).getInfProt().getXMotivo());
                }
    
                System.out.println("Status: " + retornoNfe.getProtNFe().get(0).getInfProt().getCStat() + " - " + retornoNfe.getProtNFe().get(0).getInfProt().getXMotivo());
                System.out.println("Data: " + retornoNfe.getProtNFe().get(0).getInfProt().getDhRecbto());
                System.out.println("Protocolo: " + retornoNfe.getProtNFe().get(0).getInfProt().getNProt());
    
                System.out.println("XML Final: " + XmlUtil.criaNfeProc(enviNFe, retornoNfe.getProtNFe().get(0)));
    
            } catch (NfeException | JAXBException | CertificadoException | InterruptedException e) {
                System.out.println("Erro:" + e.getMessage());
            }
    
        }
