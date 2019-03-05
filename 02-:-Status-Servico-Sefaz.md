# **Status de Serviço**

Função para consultar o Status de Serviço Da Sefaz.

    import br.com.swconsultoria.nfe.Nfe;
    import br.com.swconsultoria.nfe.dom.ConfiguracoesNfe;
    import br.com.swconsultoria.nfe.dom.enuns.AmbienteEnum;
    import br.com.swconsultoria.nfe.dom.enuns.DocumentoEnum;
    import br.com.swconsultoria.nfe.dom.enuns.EstadosEnum;
    import br.com.swconsultoria.nfe.schema_4.retConsStatServ.TRetConsStatServ;

    /**
     * @author Samuel Oliveira
     */
    public class StatusServicoTeste {
        public static void main(String[] args) {
            try {
                // Inicia As Configurações - ver https://github.com/Samuel-Oliveira/Java_NFe/wiki/1-:-Configuracoes
                Config.iniciaConfiguracoes();

                //Efetua Consulta
                TRetConsStatServ retorno = Nfe.statusServico(config, DocumentoEnum.NFE);

                //Resultado
                System.out.println();
                System.out.println("# Status: " + retorno.getCStat() + " - " + retorno.getXMotivo());
            } catch (Exception e) {
                System.err.println("# Erro: "+e.getMessage());
            }
        }
    }