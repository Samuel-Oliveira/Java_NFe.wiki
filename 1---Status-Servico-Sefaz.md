# **Status de Serviço**

Função para consultar o Status de Serviço Da Sefaz.

    import br.com.samuelweb.certificado.exception.CertificadoException;
    import br.com.samuelweb.nfe.Nfe;
    import br.com.samuelweb.nfe.dom.ConfiguracoesIniciaisNfe;
    import br.com.samuelweb.nfe.exception.NfeException;
    import br.com.samuelweb.nfe.util.ConstantesUtil;
    import br.com.samuelweb.nfe.util.Estados;
    import br.inf.portalfiscal.nfe.schema_4.retConsStatServ.TRetConsStatServ;
    
    /**
     * @author Samuel Oliveira
     */
    public class StatusServicoTeste {
    
        public static void main(String[] args) {
    
            try {
    
                // Inicia As Configurações
                ConfiguracoesIniciaisNfe config = Config.iniciaConfigurações(Estados.GO, ConstantesUtil.AMBIENTE.PRODUCAO);
    
                TRetConsStatServ retorno = Nfe.statusServico(ConstantesUtil.NFE);
                System.out.println("Status:" + retorno.getCStat());
                System.out.println("Motivo:" + retorno.getXMotivo());
                System.out.println("Data:" + retorno.getDhRecbto());
    
            } catch (CertificadoException | NfeException e) {
                System.err.println(e.getMessage());
            }
    
        }
    
    }
