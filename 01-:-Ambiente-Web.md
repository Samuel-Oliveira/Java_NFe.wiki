O Ambiente Web foi adicionado ao Projeto para evitar erros de Conflito de configurações.
Para isso, total as chamadas da Classe Nfe foram duplicadas para Classe NfeWeb possibilitando passar as configurações como parâmetro, assim você pode controlar as configurações na sessão.

Exemplo de consulta situação nfe em ambiente web:

	import br.com.samuelweb.certificado.Certificado;
	import br.com.samuelweb.certificado.CertificadoService;
	import br.com.samuelweb.nfe.NfeWeb;
	import br.com.samuelweb.nfe.dom.ConfiguracoesWebNfe;
	import br.com.samuelweb.nfe.util.ConstantesUtil;
	import br.com.samuelweb.nfe.util.Estados;
	import br.inf.portalfiscal.nfe.schema_4.retConsSitNFe.TRetConsSitNFe;
	import nfe.model.enums.TipoAmbiente;
	import utils.SchemasNFeUtils;

	public class NFeConsultaTeste {

		public static void main(String[] args) {
			try {

				String senha = "123";
				byte[] certificado = CertificadoLocalLoad.load("certificado.pfx");
				Certificado cert = CertificadoService.certificadoPfxBytes(certificado, senha);
				CertificadoService.inicializaCertificado(cert, SchemasNFeUtils.getCacertIS());

				ConfiguracoesWebNfe config = ConfiguracoesWebNfe.iniciaConfiguracoes(Estados.PR,
						String.valueOf(TipoAmbiente.HOMOLOGACAO.getId()), cert, SchemasNFeUtils.getPath());

				TRetConsSitNFe retorno = NfeWeb.consultaXml(config, "99999999999999999999999999999999999999999999",
						ConstantesUtil.NFE);
				System.out.println(retorno.getXMotivo());
			} catch (Exception e) {
				e.printStackTrace();
			} finally {
			}
		}

	}

Exemplo de como pegar o caminho dos xsd em ambiente web utils.SchemasNFeUtils:

	import java.io.InputStream;
	import java.lang.invoke.MethodHandles;
	import java.net.URL;

	public class SchemasNFeUtils {

		public static String getPath() {
			URL urlXsd = MethodHandles.lookup().lookupClass().getResource("/nfe/xsd4");
			return urlXsd.getPath();
		}
	}

Crédito e Agradecimento aos senhores:
- https://github.com/andersonscherrrer
- https://github.com/Xt-Man