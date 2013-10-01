<h3>Exemplo de 1 minuto: download</h3>

O exemplo a seguir mostra como disponibilizar o download para seu cliente.
Note novamente a simplicidade na implementação:

	@Controller
	public class PerfilController {
		
		public File foto(Perfil perfil) {
			return new File("/path/para/a/foto." + perfil.getId()+ ".jpg");
		}
	}

<h3>Adicionando mais informações no download</h3>

Se você quiser adicionar mais informações ao download você pode retornar um FileDownload:

	@Controller
	public class PerfilController {

		public Download foto(Perfil perfil) {
			File file = new File("/path/para/a/foto." + perfil.getId()+ ".jpg");
			String contentType = "image/jpg";
			String filename = perfil.getNome() + ".jpg";

			return new FileDownload(file, contentType, filename);
		}
	}

Você pode também usar a implementação InputStreamDownload para trabalhar diretamente com Streams ou ByteArrayDownload para array de bytes.

<h3>Upload</h3>

Para ativar o suporte a upload é necessário adicionar as bibliotecas commons-upload em seu classpath ou um servlet container que implemente a funcionalidade de upload.

<h3>Exemplo de 1 minuto: upload</h3>

O primeiro exemplo será baseado na funcionalidade de upload multipart.

	@Controller
	public class PerfilController {

		@Inject private final PerfilDao dao;
		
		public void atualizaFoto(Perfil perfil, UploadedFile foto) {
			try (InputStream input = file.getFile()) {
				dao.atribui(input, perfil);
			}
		}
	}

<h3>Mais sobre Upload</h3>

O UploadedFile retorna o arquivo como um `InputStream`. Se você quiser copiar para um arquivo no disco facilmente, basta usar a classe `Files` do Java 7:

	public void atualizaFoto(Perfil perfil, UploadedFile foto) {
		try (InputStream input = file.getFile()) {
			File fotoSalva = new File();
			Files.write(input, fotoSalva);
			dao.atribui(fotoSalva, perfil);
		}
	}

<h3>Sobrescrevendo as configurações de upload</h3>

Você pode alterar as configurações de upload sobrescrevendo a classe `MultipartConfig`. No exemplo abaixo é alterado o tamanho máximo de upload.

	@Specializes
	@ApplicationScoped
	public class CustomMultipartConfig extends DefaultMultipartConfig {
		
		public long getSizeLimit() {
			return 50 * 1024 * 1024; // 50MB
		}
	}

<h3>Alterando o formulário de envio</h3>

Para que o browser possa fazer o upload corretamente, você precisa adicionar o atributo enctype para multipart/form-data:

	<form action="minha-action" method="post" enctype="multipart/form-data">

<h3>Validando o upload</h3>

Quando o tamanho máximo para upload de arquivo exceder o valor configurado, o VRaptor adiciona uma mensagem no objeto `Validator`.