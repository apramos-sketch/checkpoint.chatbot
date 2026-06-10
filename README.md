
using Microsoft.AspNetCore.Mvc;
using CheckpointX.Models;

namespace CheckpointX.Controllers
{
    public class HomeController : Controller
    {
        public IActionResult Index()
        {
            return View();
        }

        [HttpPost]
        public IActionResult Resultado(EnderecoModel model)
        {
            return View(model);
        }
    }
}

namespace CheckpointX.Models
{
    public class EnderecoModel
    {
        public string Cep { get; set; }
        public string Logradouro { get; set; }
        public string Bairro { get; set; }
        public string Cidade { get; set; }
        public string UF { get; set; }
    }
}

@model CheckpointX.Models.EnderecoModel

<h2>Consulta de CEP</h2>

<form asp-action="Resultado" method="post">
    <label>CEP</label>
    <input type="text" id="cep" name="Cep" />

    <label>Logradouro</label>
    <input type="text" id="logradouro" name="Logradouro" />

    <label>Bairro</label>
    <input type="text" id="bairro" name="Bairro" />

    <label>Cidade</label>
    <input type="text" id="cidade" name="Cidade" />

    <label>UF</label>
    <input type="text" id="uf" name="UF" />

    <button type="submit">Enviar</button>
</form>

<script src="https://code.jquery.com/jquery-3.7.1.min.js"></script>

<script>
$("#cep").blur(function () {
    var cep = $(this).val().replace(/\D/g, '');

    $.getJSON("https://viacep.com.br/ws/" + cep + "/json/", function (dados) {
        $("#logradouro").val(dados.logradouro);
        $("#bairro").val(dados.bairro);
        $("#cidade").val(dados.localidade);
        $("#uf").val(dados.uf);
    });
});
</script>

@model CheckpointX.Models.EnderecoModel

<h2>Dados Recebidos</h2>

<p><strong>CEP:</strong> @Model.Cep</p>
<p><strong>Logradouro:</strong> @Model.Logradouro</p>
<p><strong>Bairro:</strong> @Model.Bairro</p>
<p><strong>Cidade:</strong> @Model.Cidade</p>
<p><strong>UF:</strong> @Model.UF</p>
[CheckpointX_Chatbot.zip](https://github.com/user-attachments/files/28775745/CheckpointX_Chatbot.zip)
