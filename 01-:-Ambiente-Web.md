O Ambiente Web foi adicionado ao Projeto para evitar erros de Conflito de configurações.
Para isso, total as chamadas da Classe Nfe foram duplicadas para Classe NfeWeb possibilitando passar as configurações como parâmetro, assim você pode controlar as configurações na sessão.

Exemplo de consulta Status Serviço nfe em ambiente web:

    import br.com.samuelweb.certificado.Certificado;
    import br.com.samuelweb.certificado.CertificadoService;
    import br.com.samuelweb.nfe.NfeWeb;
    import br.com.samuelweb.nfe.dom.ConfiguracoesWebNfe;
    import br.com.samuelweb.nfe.util.ConstantesUtil;
    import br.com.samuelweb.nfe.util.Estados;
    import br.inf.portalfiscal.nfe.schema_4.retConsStatServ.TRetConsStatServ;
    
    import java.lang.invoke.MethodHandles;
    
    /**
     * @author Samuel Oliveira
     */
    public class StatusServicoWebTeste {
    
        public static void main(String[] args) {
    
            try {
    
                // Inicia As Certificado
                Certificado certificado = CertificadoService.certificadoPfx("d:/teste/certificado.pfx", "123456");
                //Esse Objeto Você pode guardar em uma Session.
                ConfiguracoesWebNfe config = ConfiguracoesWebNfe.iniciaConfiguracoes(Estados.GO,
                        ConstantesUtil.AMBIENTE.HOMOLOGACAO,
                        certificado,
                        MethodHandles.lookup().lookupClass().getResource("/schemas").getPath(), //PEGAR SCHEMAS EM AMBIENTE WEB ESTA PASTA ESTA DENTRO DE RESOURCES
                        false);
    
    
                TRetConsStatServ retorno = NfeWeb.statusServico(config, ConstantesUtil.NFCE);
                System.out.println("Status:" + retorno.getCStat());
                System.out.println("Motivo:" + retorno.getXMotivo());
                System.out.println("Data:" + retorno.getDhRecbto());
    
            } catch (Exception e) {
                System.err.println(e.getMessage());
            }
    
        }
    
    }

Crédito e Agradecimento aos senhores:
- https://github.com/andersonscherrrer
- https://github.com/Xt-Man