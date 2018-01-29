# **Manifestação Nfe**

Função para Manifestar a NFe Recebida na Sefaz.

    import br.com.samuelweb.certificado.exception.CertificadoException;
    import br.com.samuelweb.nfe.Nfe;
    import br.com.samuelweb.nfe.dom.ConfiguracoesIniciaisNfe;
    import br.com.samuelweb.nfe.dom.Enum.StatusEnum;
    import br.com.samuelweb.nfe.dom.Enum.TipoManifestacao;
    import br.com.samuelweb.nfe.exception.NfeException;
    import br.com.samuelweb.nfe.util.ConstantesUtil;
    import br.com.samuelweb.nfe.util.Estados;
    import br.com.samuelweb.nfe.util.XmlUtil;
    import br.inf.portalfiscal.nfe.schema.envConfRecebto.TRetEnvEvento;
    
    /**
     * @author Samuel Oliveira
     */
    public class ManifestacaoTeste {
    
        public static void main(String[] args) {
    
            try {
    
                // Inicia As Configurações - ver https://github.com/Samuel-Oliveira/Java_NFe/wiki/1-:-Configuracoes
                Config.iniciaConfiguracoes();
    
                String chave = "XXX";
                String cnpj = "XXX";
                String motivo = null;
                TipoManifestacao tipoManifestacao = TipoManifestacao.CIENCIA_DA_OPERACAO;
    
                TRetEnvEvento retorno = Nfe.manifestacao(chave, tipoManifestacao, cnpj, motivo, XmlUtil.dataNfe());
    
                if (!StatusEnum.LOTE_EVENTO_PROCESSADO.getCodigo().equals(retorno.getCStat())) {
                    throw new NfeException("Status:" + retorno.getCStat() + " - Motivo:" + retorno.getXMotivo());
                }
    
                if (!StatusEnum.EVENTO_VINCULADO.getCodigo().equals(retorno.getRetEvento().get(0).getInfEvento().getCStat())) {
                    throw new NfeException("Status:" + retorno.getRetEvento().get(0).getInfEvento().getCStat() + " - Motivo:" + retorno.getRetEvento().get(0).getInfEvento().getXMotivo());
                }
    
                System.out.println("Status:" + retorno.getRetEvento().get(0).getInfEvento().getCStat());
                System.out.println("Motivo:" + retorno.getRetEvento().get(0).getInfEvento().getXMotivo());
                System.out.println("Data:" + retorno.getRetEvento().get(0).getInfEvento().getDhRegEvento());
    
            } catch (CertificadoException | NfeException e) {
                System.err.println(e.getMessage());
            }
    
        }
    
    }
