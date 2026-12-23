package com.example.teste2

import android.Manifest
import android.app.AlarmManager
import android.app.NotificationChannel
import android.app.NotificationManager
import android.app.PendingIntent
import android.content.BroadcastReceiver
import android.content.ContentUris
import android.content.ContentValues
import android.content.ClipData
import android.content.Context
import android.content.Intent
import android.content.SharedPreferences
import android.content.pm.PackageManager
import android.graphics.Bitmap
import android.graphics.BitmapFactory
import android.graphics.Canvas
import android.graphics.Color
import android.graphics.Matrix
import android.graphics.Paint
import android.graphics.Path
import android.graphics.Rect
import android.graphics.RectF
import android.graphics.pdf.PdfDocument
import android.media.ExifInterface
import android.net.Uri
import android.os.Build
import android.os.Bundle
import android.os.Environment
import android.provider.MediaStore
import android.provider.OpenableColumns
import android.webkit.MimeTypeMap
import android.widget.Toast
import androidx.activity.ComponentActivity
import androidx.activity.compose.rememberLauncherForActivityResult
import androidx.activity.compose.setContent
import androidx.activity.result.contract.ActivityResultContracts
import androidx.compose.foundation.BorderStroke
import androidx.compose.foundation.Canvas as ComposeCanvas
import androidx.compose.foundation.Image
import androidx.compose.foundation.background
import androidx.compose.foundation.border
import androidx.compose.foundation.clickable
import androidx.compose.foundation.horizontalScroll
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.items
import androidx.compose.foundation.rememberScrollState
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.foundation.text.KeyboardOptions
import androidx.compose.foundation.verticalScroll
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.draw.alpha
import androidx.compose.ui.geometry.CornerRadius
import androidx.compose.ui.geometry.Offset
import androidx.compose.ui.geometry.Size
import androidx.compose.ui.graphics.Color as ComposeColor
import androidx.compose.ui.graphics.asImageBitmap
import androidx.compose.ui.graphics.drawscope.Fill
import androidx.compose.ui.graphics.drawscope.Stroke
import androidx.compose.ui.layout.ContentScale
import androidx.compose.ui.platform.LocalClipboardManager
import androidx.compose.ui.platform.LocalContext
import androidx.compose.ui.res.painterResource
import androidx.compose.ui.text.AnnotatedString
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.text.input.KeyboardType
import androidx.compose.ui.text.style.TextAlign
import androidx.compose.ui.text.style.TextOverflow
import androidx.compose.ui.unit.Dp
import androidx.compose.ui.unit.dp
import androidx.compose.ui.unit.sp
import androidx.core.app.NotificationCompat
import androidx.core.app.NotificationManagerCompat
import androidx.core.content.ContextCompat
import androidx.core.content.FileProvider
import com.google.zxing.BarcodeFormat
import com.google.zxing.EncodeHintType
import com.google.zxing.qrcode.QRCodeWriter
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.delay
import kotlinx.coroutines.launch
import kotlinx.coroutines.withContext
import org.json.JSONArray
import org.json.JSONObject
import java.io.ByteArrayInputStream
import java.io.File
import java.io.FileInputStream
import java.io.FileOutputStream
import java.io.IOException
import java.io.OutputStream
import java.net.HttpURLConnection
import java.net.URL
import java.security.MessageDigest
import java.text.NumberFormat
import java.text.SimpleDateFormat
import java.util.*
import java.util.concurrent.TimeUnit
import java.util.zip.ZipEntry
import java.util.zip.ZipInputStream
import java.util.zip.ZipOutputStream

private const val CANAL_LEITURA_ID = "canal_leitura_energia_v1"
private const val CANAL_VENCIMENTO_ID = "canal_vencimento_inquilino_v1"
private const val CANAL_LEMBRETE_ID = "canal_lembrete_diario_v1"
private const val EXTRA_UNIDADE_ID = "extra_unidade_id"
private const val EXTRA_IMOVEL = "extra_imovel"
private const val EXTRA_LOCATARIO = "extra_locatario"
private const val EXTRA_DATA_REFERENCIA = "extra_data_referencia"
private const val EXTRA_TIPO_NOTIFICACAO = "extra_tipo_notificacao"
private const val TIPO_NOTIF_LEITURA = "LEITURA"
private const val TIPO_NOTIF_VENCIMENTO = "VENCIMENTO"
private const val TIPO_NOTIF_LEMBRETE = "LEMBRETE"
private const val RESIDENCIAL_LARA = "lara_alves"
private const val RESIDENCIAL_LIMA = "lima"
private const val PREF_RESIDENCIAL_ATIVO = "residencial_ativo"
private const val PREF_ONBOARDING_CONCLUIDO = "onboarding_concluido"
private const val PREF_NOME_RESIDENCIAL_PRINCIPAL = "nome_residencial_principal"
private const val PREF_NOME_RESIDENCIAL_LIMA = "nome_residencial_lima"
private const val PREF_ENDERECO_RESIDENCIAL = "endereco_residencial_principal"
private const val PREF_CIDADE_RESIDENCIAL = "cidade_residencial_principal"
private const val PREF_RESIDENCIAIS_CADASTRADOS = "residenciais_cadastrados_v1"
private const val PREF_ULTIMO_BACKUP = "ultimo_backup"
private const val PREF_ULTIMA_VERIFICACAO_UPDATE = "ultima_verificacao_update"
private const val INTERVALO_VERIFICACAO_UPDATE_MS = 24L * 60L * 60L * 1000L
private const val PREF_ULTIMO_RELATORIO_MENSAL = "ultimo_relatorio_mensal_ref"
private const val PREFS_NAME = "residencial_lara_alves_prefs"
private const val PREF_TEMA = "tema_app"
private const val PREF_ESTILO_CARTAO = "estilo_cartao"
private const val PREFS_OBRA = "obra_ativa_prefs"
private const val CHAVE_SERVICOS = "servicos_mao_de_obra"
private const val CHAVE_NOTAS_FISCAIS = "notas_fiscais"
private const val CHAVE_HISTORICO_PAGAMENTOS = "historico_pagamentos_v1"
private const val CHAVE_DADOS_LOCADOR_LARA = "dados_locador_lara"
private const val CHAVE_DADOS_LOCADOR_LIMA = "dados_locador_lima"
private const val CHAVE_CLAUSULAS_LARA = "clausulas_lara"
private const val CHAVE_CLAUSULAS_LIMA = "clausulas_lima"
private const val ENDERECO_PADRAO_LARA = ""
private const val ENDERECO_PADRAO_LIMA = ""
private const val NOME_RESIDENCIAL_PADRAO_LARA = "Residencial Lara Alves"
private const val NOME_RESIDENCIAL_PADRAO_LIMA = "Residencial Lima"
private const val PASTA_PUBLICIDADE = "publicidade"
private const val PREFIXO_PUBLICIDADE_INSTAGRAM = "publicidade_instagram_"

private val OPCOES_DESTINO_DESPESA = listOf(
    "Todos",
    "Kitnet A",
    "Kitnet B",
    "Kitnet C",
    "Kitnet D",
    "Kitnet E",
    "Kitnet F",
    "Kitnet G",
    "Kitnet H",
    "Kitnet I"
)

data class UnidadeResidencial(
    val id: String = UUID.randomUUID().toString(),
    val residencialId: String = RESIDENCIAL_LARA,
    val condominio: String = "RESIDENCIAL",
    val imovel: String,
    val locatario: String,
    val cpf: String,
    val contato: String = "",
    val chavePix: String = "",
    val vencimentoTexto: String,
    val valorAluguel: Double,
    val valorAgua: Double,
    val tarifaEnergia: Double,
    val energiaFixa: Boolean = false,
    val ultimaLeitura: Double,
    val dataLeituraManual: String = "",
    val inicioContrato: String,
    val vencimentoContrato: String,
    val dataLimiteMoradia: String = "",
    val valorCaucao: Double = 0.0,
    val dataPagamentoCaucao: String = "",
    val nomeArquivoContrato: String = "",
    val caminhoContratoPdf: String = ""
)

data class FaturaFechada(
    val unidadeId: String,
    val referencia: String,
    val dataFechamento: String,
    val leituraAnterior: Double,
    val leituraAtual: Double,
    val consumoEnergia: Double,
    val valorAluguelUnitario: Double,
    val valorAguaUnitario: Double,
    val tarifaEnergiaUnitaria: Double,
    val energiaFixa: Boolean = false,
    val totalAluguel: Double,
    val totalAgua: Double,
    val totalEnergia: Double,
    val valorTotal: Double,
    val pago: Boolean = false,
    val dataPagamento: String = "",
    val caminhoFotoMedidor: String = "",
    val mostrarQrCode: Boolean = true,
    val chavePixFatura: String = ""
)

data class Despesa(
    val id: String = UUID.randomUUID().toString(),
    val residencialId: String = RESIDENCIAL_LARA,
    val data: String,
    val descricao: String,
    val valor: Double,
    val mesReferencia: String,
    val destino: String = "Geral"
)

data class RegistroPagamento(
    val id: String = UUID.randomUUID().toString(),
    val unidadeId: String,
    val imovel: String,
    val locatario: String,
    val mesReferencia: String,
    val valor: Double,
    val status: String,
    val dataPagamento: String = "",
    val timestamp: Long = System.currentTimeMillis()
)

data class DocumentoHistorico(
    val id: String = UUID.randomUUID().toString(),
    val unidadeId: String,
    val imovel: String,
    val locatario: String,
    val cpf: String,
    val tipo: String,
    val titulo: String,
    val referencia: String,
    val dataGeracao: String,
    val valorTotal: Double,
    val texto: String,
    val caminhoPdf: String,
    val contratoEncerrado: Boolean = false,
    val dataEncerramentoContrato: String = "",
    val timestamp: Long = System.currentTimeMillis()
)

data class ContratoEncerradoRegistro(
    val id: String = UUID.randomUUID().toString(),
    val unidade: UnidadeResidencial,
    val dataEncerramento: String,
    val documentos: List<DocumentoHistorico>
)

data class DadosDocumentoGerado(
    val tipo: String,
    val titulo: String,
    val texto: String,
    val referencia: String,
    val dataEmissaoRecibo: String = "",
    val faturaFechada: Boolean = false,
    val ehReciboCaucao: Boolean = false,
    val unidade: UnidadeResidencial,
    val leituraAnterior: Double,
    val leituraAtual: Double,
    val consumoEnergia: Double,
    val valorAluguelUnitario: Double,
    val valorAguaUnitario: Double,
    val tarifaEnergiaUnitaria: Double,
    val energiaFixa: Boolean = false,
    val totalAluguel: Double,
    val totalAgua: Double,
    val totalEnergia: Double,
    val valorTotal: Double,
    val caminhoFotoMedidor: String = "",
    val mostrarQrCode: Boolean = true,
    val chavePixFatura: String = ""
)

data class ServicoMaoDeObra(
    val id: Long,
    val data: String,
    val tipo: String,
    val responsavel: String,
    val valor: String,
    val formaPagamento: String
)

data class NotaFiscal(
    val id: String = UUID.randomUUID().toString(),
    val titulo: String = "",
    val caminhoPdf: String = ""
)

data class DadosContrato(
    val rgLocatario: String = "",val naoInformarRg: Boolean = false,
    val dataNascimentoLocatario: String = "",
    val estadoCivilLocatario: String = "Solteiro(a)",
    val naoInformarEstadoCivil: Boolean = false,
    val nomeLocador: String = "",
    val nacionalidadeLocador: String = "Brasileiro(a)",
    val profissaoLocador: String = "",
    val estadoCivilLocador: String = "Casado",
    val rgLocador: String = "",
    val cpfLocador: String = "",
    val enderecoLocador: String = "",
    val enderecoImovel: String = "",
    val nomeResidencial: String = "",
    val dataAssinatura: String = "",
    val cidadeAssinatura: String = "Coruripe-Alagoas"
)

private val ResidencialColorScheme = lightColorScheme(
    primary = ComposeColor(0xFF3E7555),
    onPrimary = ComposeColor.White,
    primaryContainer = ComposeColor(0xFFDCEBE2),
    onPrimaryContainer = ComposeColor(0xFF142B1E),
    secondary = ComposeColor(0xFF9C7A1E),
    onSecondary = ComposeColor.White,
    secondaryContainer = ComposeColor(0xFFFBF1D3),
    onSecondaryContainer = ComposeColor(0xFF2B2004),
    tertiaryContainer = ComposeColor(0xFFE5F0EA),
    onTertiaryContainer = ComposeColor(0xFF172D21),
    background = ComposeColor(0xFFF5F8F6),
    onBackground = ComposeColor(0xFF16211B),
    surface = ComposeColor(0xFFFCFEFD),
    onSurface = ComposeColor(0xFF16211B)
)

private val DarkResidencialColorScheme = darkColorScheme(
    primary = ComposeColor(0xFFA5D6A7),
    onPrimary = ComposeColor(0xFF00391A),
    primaryContainer = ComposeColor(0xFF2E4F35),
    onPrimaryContainer = ComposeColor(0xFFDCEBE2),
    secondary = ComposeColor(0xFFE3BE4B),
    onSecondary = ComposeColor(0xFF3E2D00),
    secondaryContainer = ComposeColor(0xFF5A4417),
    onSecondaryContainer = ComposeColor(0xFFFBF1D3),
    tertiaryContainer = ComposeColor(0xFF1E2B23),
    onTertiaryContainer = ComposeColor(0xFFE5F0EA),
    background = ComposeColor(0xFF121212),
    onBackground = ComposeColor(0xFFE0E0E0),
    surface = ComposeColor(0xFF1E1E1E),
    onSurface = ComposeColor(0xFFE0E0E0)
)

private data class PaletaCartao(
    val fundoCartao: ComposeColor,
    val corBorda: ComposeColor,
    val corTitulo: ComposeColor,
    val corSubtitulo: ComposeColor,
    val corInicio: ComposeColor,
    val corFim: ComposeColor,
    val corCardInterno: ComposeColor,
    val corTextoInterno: ComposeColor,
    val corBotaoFatura: ComposeColor,
    val corTextoBotaoFatura: ComposeColor,
    val corBotaoRecibo: ComposeColor,
    val corTextoBotaoRecibo: ComposeColor,
    val corDivisor: ComposeColor,
    val elevacao: Dp,
    val formato: RoundedCornerShape,
    val paddingInterno: Dp
)

@Composable
private fun obterPaletaCartao(estilo: String): PaletaCartao {
    val cs = MaterialTheme.colorScheme
    return when (estilo) {
        "padrao" -> PaletaCartao(
            fundoCartao = cs.surface.copy(alpha = 0.94f),
            corBorda = cs.primaryContainer,
            corTitulo = cs.onSurface,
            corSubtitulo = cs.onSurfaceVariant,
            corInicio = cs.onSurfaceVariant,
            corFim = cs.primary,
            corCardInterno = cs.tertiaryContainer.copy(alpha = 0.65f),
            corTextoInterno = cs.onTertiaryContainer,
            corBotaoFatura = cs.primary,
            corTextoBotaoFatura = cs.onPrimary,
            corBotaoRecibo = cs.secondaryContainer,
            corTextoBotaoRecibo = cs.onSecondaryContainer,
            corDivisor = cs.outlineVariant,
            elevacao = 2.dp, formato = RoundedCornerShape(12.dp), paddingInterno = 14.dp
        )
        "minimalista" -> PaletaCartao(
            fundoCartao = ComposeColor(0xFF1E2528), corBorda = ComposeColor(0xFF3A4A52),
            corTitulo = ComposeColor.White, corSubtitulo = ComposeColor(0xFF90A4AE),
            corInicio = ComposeColor(0xFF78909C), corFim = ComposeColor(0xFFB0BEC5),
            corCardInterno = ComposeColor(0xFF263238), corTextoInterno = ComposeColor(0xFFCFD8DC),
            corBotaoFatura = ComposeColor(0xFFA8C0CC), corTextoBotaoFatura = ComposeColor(0xFF1E2528),
            corBotaoRecibo = ComposeColor(0xFF2F4858), corTextoBotaoRecibo = ComposeColor.White,
            corDivisor = ComposeColor(0xFF3A4A52),
            elevacao = 0.dp, formato = RoundedCornerShape(4.dp), paddingInterno = 10.dp
        )
        "compacto" -> PaletaCartao(
            fundoCartao = ComposeColor(0xFF1A2420), corBorda = ComposeColor(0xFF2E4F35),
            corTitulo = ComposeColor.White, corSubtitulo = ComposeColor(0xFFB8C9BE),
            corInicio = ComposeColor(0xFF81C784), corFim = ComposeColor(0xFFA5D6A7),
            corCardInterno = ComposeColor(0xFF24302A), corTextoInterno = ComposeColor(0xFFCFE8D6),
            corBotaoFatura = ComposeColor(0xFF81C784), corTextoBotaoFatura = ComposeColor(0xFF0A1410),
            corBotaoRecibo = ComposeColor(0xFF2E4F35), corTextoBotaoRecibo = ComposeColor.White,
            corDivisor = ComposeColor(0xFF2E4F35),
            elevacao = 1.dp, formato = RoundedCornerShape(8.dp), paddingInterno = 8.dp
        )
        "destaque" -> PaletaCartao(
            fundoCartao = ComposeColor(0xFF0A1F15), corBorda = ComposeColor(0xFF2ECC71),
            corTitulo = ComposeColor.White, corSubtitulo = ComposeColor(0xFF82E0AA),
            corInicio = ComposeColor(0xFF82E0AA), corFim = ComposeColor(0xFFA9DFBF),
            corCardInterno = ComposeColor(0xFF143020), corTextoInterno = ComposeColor(0xFFD4EFDF),
            corBotaoFatura = ComposeColor(0xFF2ECC71), corTextoBotaoFatura = ComposeColor(0xFF0A1F15),
            corBotaoRecibo = ComposeColor(0xFFE67E22), corTextoBotaoRecibo = ComposeColor(0xFF0A1F15),
            corDivisor = ComposeColor(0xFF2ECC71),
            elevacao = 2.dp, formato = RoundedCornerShape(12.dp), paddingInterno = 14.dp
        )
        "classico" -> PaletaCartao(
            fundoCartao = ComposeColor(0xFF1A1410), corBorda = ComposeColor(0xFFB8860B),
            corTitulo = ComposeColor.White, corSubtitulo = ComposeColor(0xFFDAA520),
            corInicio = ComposeColor(0xFFD4A843), corFim = ComposeColor(0xFFE8C547),
            corCardInterno = ComposeColor(0xFF2A2015), corTextoInterno = ComposeColor(0xFFEAD9B0),
            corBotaoFatura = ComposeColor(0xFFD4C5A9), corTextoBotaoFatura = ComposeColor(0xFF1A1410),
            corBotaoRecibo = ComposeColor(0xFF5A4417), corTextoBotaoRecibo = ComposeColor.White,
            corDivisor = ComposeColor(0xFFB8860B),
            elevacao = 1.dp, formato = RoundedCornerShape(6.dp), paddingInterno = 12.dp
        )
        "moderno" -> PaletaCartao(
            fundoCartao = ComposeColor(0xFF1A0F2E), corBorda = ComposeColor(0xFF9C27B0),
            corTitulo = ComposeColor.White, corSubtitulo = ComposeColor(0xFF4DB6AC),
            corInicio = ComposeColor(0xFF26A69A), corFim = ComposeColor(0xFF80CBC4),
            corCardInterno = ComposeColor(0xFF2D1B4E), corTextoInterno = ComposeColor(0xFFD1C4E9),
            corBotaoFatura = ComposeColor(0xFF26A69A), corTextoBotaoFatura = ComposeColor(0xFF0A1410),
            corBotaoRecibo = ComposeColor(0xFF9C27B0), corTextoBotaoRecibo = ComposeColor.White,
            corDivisor = ComposeColor(0xFF9C27B0),
            elevacao = 4.dp, formato = RoundedCornerShape(20.dp), paddingInterno = 16.dp
        )
        else -> obterPaletaCartao("padrao")
    }
}

data class ResidencialInfo(
    val id: String,
    val nome: String,
    val endereco: String = ""
)

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        criarCanaisNotificacao(this)
        garantirResidenciaisMigrados(this)
        verificarBackupPreAtualizacao(this)
        setContent {
            val prefs = getSharedPreferences(PREFS_NAME, Context.MODE_PRIVATE)
            val temaAtual = prefs.getString(PREF_TEMA, "escuro") ?: "escuro"
            MaterialTheme(
                colorScheme = if (temaAtual == "claro") ResidencialColorScheme else DarkResidencialColorScheme
            ) {
                Surface(modifier = Modifier.fillMaxSize(), color = MaterialTheme.colorScheme.background) {
                    var mostrarSplash by remember { mutableStateOf(true) }
                    var onboardingConcluido by remember {
                        mutableStateOf(
                            prefs.getBoolean(PREF_ONBOARDING_CONCLUIDO, false) ||
                            prefs.contains("unidades_v5") ||
                            prefs.contains(PREF_RECIBOS_EMITENTE)
                        )
                    }
                    LaunchedEffect(Unit) {
                        delay(3000)
                        mostrarSplash = false
                    }
                    if (mostrarSplash) TelaSplash()
                    else if (!onboardingConcluido) TelaBoasVindas { onboardingConcluido = true }
                    else AppResidencialAlugueis()
                }
            }
        }
    }
}

@Composable
fun TelaBoasVindas(onConcluido: () -> Unit) {
    val context = LocalContext.current
    val prefs = context.getSharedPreferences(PREFS_NAME, Context.MODE_PRIVATE)
    var tela by remember { mutableStateOf("boas_vindas") }
    var nomeResidencial by remember { mutableStateOf("") }
    var nomeProprietario by remember { mutableStateOf("") }
    var documentoProprietario by remember { mutableStateOf("") }
    var endereco by remember { mutableStateOf("") }
    var cidade by remember { mutableStateOf("") }

    val launcherBackup = rememberLauncherForActivityResult(ActivityResultContracts.OpenDocument()) { uri ->
        if (uri != null) {
            val sucesso = restaurarBackupZip(context, uri)
            if (sucesso) {
                prefs.edit().putBoolean(PREF_ONBOARDING_CONCLUIDO, true).apply()
                Toast.makeText(context, "Backup restaurado com sucesso.", Toast.LENGTH_LONG).show()
                onConcluido()
            } else {
                Toast.makeText(context, "Não foi possível restaurar este backup.", Toast.LENGTH_LONG).show()
            }
        }
    }

    Surface(Modifier.fillMaxSize(), color = MaterialTheme.colorScheme.background) {
        Column(
            modifier = Modifier.fillMaxSize().verticalScroll(rememberScrollState()).padding(24.dp),
            verticalArrangement = Arrangement.Center,
            horizontalAlignment = Alignment.CenterHorizontally
        ) {
            if (tela == "boas_vindas") {
                Text("Kitnets", fontSize = 32.sp, fontWeight = FontWeight.Bold)
                Spacer(Modifier.height(8.dp))
                Text("Gestão de aluguéis", style = MaterialTheme.typography.bodyLarge)
                Spacer(Modifier.height(36.dp))
                Button(onClick = { tela = "criar" }, modifier = Modifier.fillMaxWidth()) {
                    Text("Criar meu residencial")
                }
                Spacer(Modifier.height(10.dp))
                OutlinedButton(onClick = { launcherBackup.launch(arrayOf("application/zip", "application/octet-stream")) }, modifier = Modifier.fillMaxWidth()) {
                    Text("Restaurar backup")
                }
                Spacer(Modifier.height(10.dp))
                TextButton(onClick = {
                    prefs.edit().putBoolean(PREF_ONBOARDING_CONCLUIDO, true).apply()
                    onConcluido()
                }) { Text("Pular por enquanto") }
            } else {
                Text("Meu residencial", fontSize = 24.sp, fontWeight = FontWeight.Bold)
                Spacer(Modifier.height(16.dp))
                OutlinedTextField(nomeResidencial, { nomeResidencial = it }, label = { Text("Nome do residencial") }, modifier = Modifier.fillMaxWidth())
                OutlinedTextField(nomeProprietario, { nomeProprietario = it }, label = { Text("Nome do proprietário") }, modifier = Modifier.fillMaxWidth())
                OutlinedTextField(documentoProprietario, { documentoProprietario = it }, label = { Text("CPF ou CNPJ") }, modifier = Modifier.fillMaxWidth())
                OutlinedTextField(endereco, { endereco = it }, label = { Text("Endereço do residencial") }, modifier = Modifier.fillMaxWidth())
                OutlinedTextField(cidade, { cidade = it }, label = { Text("Cidade") }, modifier = Modifier.fillMaxWidth())
                Spacer(Modifier.height(16.dp))
                Button(
                    onClick = {
                        if (nomeResidencial.isBlank()) {
                            Toast.makeText(context, "Informe o nome do residencial.", Toast.LENGTH_SHORT).show()
                            return@Button
                        }
                        val listaExistente = carregarResidenciais(context)
                        val primeiroResidencial = if (listaExistente.isEmpty()) {
                            adicionarResidencial(context, nomeResidencial, endereco)
                        } else {
                            listaExistente.first()
                        }
                        prefs.edit().apply {
                            if (primeiroResidencial.id == RESIDENCIAL_LARA) putString(PREF_NOME_RESIDENCIAL_PRINCIPAL, nomeResidencial)
                            if (primeiroResidencial.id == RESIDENCIAL_LARA) putString(PREF_ENDERECO_RESIDENCIAL, endereco)
                            putString(PREF_CIDADE_RESIDENCIAL, cidade)
                            putString(PREF_RESIDENCIAL_ATIVO, primeiroResidencial.id)
                            putBoolean(PREF_ONBOARDING_CONCLUIDO, true)
                            apply()
                        }
                        salvarDadosLocador(
                            context, primeiroResidencial.id,
                            DadosContrato(
                                nomeLocador = nomeProprietario,
                                nacionalidadeLocador = "",
                                profissaoLocador = "",
                                estadoCivilLocador = "",
                                rgLocador = "",
                                cpfLocador = documentoProprietario,
                                enderecoLocador = endereco,
                                enderecoImovel = endereco,
                                nomeResidencial = nomeResidencial,
                                cidadeAssinatura = cidade
                            )
                        )
                        onConcluido()
                    },
                    modifier = Modifier.fillMaxWidth()
                ) { Text("Começar a usar") }
                Text(
                    "Você pode cadastrar logo, fotos e assinatura nas configurações do residencial.",
                    style = MaterialTheme.typography.labelSmall,
                    color = MaterialTheme.colorScheme.secondary
                )
                TextButton(onClick = { tela = "boas_vindas" }) { Text("Voltar") }
            }
        }
    }
}

@Composable
fun TelaSplash() {
    val context = LocalContext.current
    val versionName = try {
        context.packageManager.getPackageInfo(context.packageName, 0).versionName ?: "1.16"
    } catch (_: Exception) { "1.16" }
    val prefs = context.getSharedPreferences(PREFS_NAME, Context.MODE_PRIVATE)
    val residencialAtivo = prefs.getString(PREF_RESIDENCIAL_ATIVO, RESIDENCIAL_LARA) ?: RESIDENCIAL_LARA
    val bmpCustom = remember(residencialAtivo) {
        carregarBitmapImagemApp(context, "logo_inicial", residencialAtivo)
    }
    val nomeLogo = if (residencialAtivo == RESIDENCIAL_LIMA) "logo_splash_lima" else "logo_splash"
    val resId = remember(residencialAtivo) {
        context.resources.getIdentifier(nomeLogo, "drawable", context.packageName)
    }
    Box(
        modifier = Modifier.fillMaxSize().background(ComposeColor(0xFF5A865D)),
        contentAlignment = Alignment.Center
    ) {
        if (bmpCustom != null) {
            Image(
                bitmap = bmpCustom.asImageBitmap(),
                contentDescription = "Logo",
                contentScale = ContentScale.Fit,
                modifier = Modifier.fillMaxSize()
            )
        } else if (resId != 0) {
            Image(
                painter = painterResource(id = resId),
                contentDescription = "Logo",
                contentScale = ContentScale.Fit,
                modifier = Modifier.fillMaxSize()
            )
        }
        Column(
            modifier = Modifier.align(Alignment.BottomCenter).padding(bottom = 32.dp),
            horizontalAlignment = Alignment.CenterHorizontally
        ) {
            Text(text = "Desenvolvido por Kledson Alves", style = MaterialTheme.typography.labelSmall, color = ComposeColor.Black.copy(alpha = 0.8f))
            Text(text = "Versão $versionName", style = MaterialTheme.typography.labelSmall, color = ComposeColor.Black.copy(alpha = 0.8f))
        }
    }
}

@Composable
fun IconeCopiarFolhas(modifier: Modifier = Modifier, tint: ComposeColor = MaterialTheme.colorScheme.primary) {
    ComposeCanvas(modifier = modifier.size(20.dp)) {
        val stroke = 1.8.dp.toPx()
        val w = size.width
        val h = size.height
        drawRoundRect(color = tint, topLeft = Offset(w * 0.34f, h * 0.14f), size = Size(w * 0.52f, h * 0.62f), cornerRadius = CornerRadius(2.dp.toPx(), 2.dp.toPx()), style = Stroke(width = stroke))
        drawRoundRect(color = ComposeColor.White, topLeft = Offset(w * 0.14f, h * 0.28f), size = Size(w * 0.52f, h * 0.62f), cornerRadius = CornerRadius(2.dp.toPx(), 2.dp.toPx()), style = Fill)
        drawRoundRect(color = tint, topLeft = Offset(w * 0.14f, h * 0.28f), size = Size(w * 0.52f, h * 0.62f), cornerRadius = CornerRadius(2.dp.toPx(), 2.dp.toPx()), style = Stroke(width = stroke))
    }
}

@Composable
fun DialogSobreApp(residencialAtivo: String, onDismiss: () -> Unit) {
    val context = LocalContext.current
    val clipboard = LocalClipboardManager.current
    val versionName = try {
        context.packageManager.getPackageInfo(context.packageName, 0).versionName ?: "1.16"
    } catch (_: Exception) { "1.16" }
    val nomeApp = "Kitnets - ${nomeResidencialPara(context, residencialAtivo)}"
    AlertDialog(
        onDismissRequest = onDismiss,
        title = { Text("ℹ️ Sobre o App", fontWeight = FontWeight.Bold) },
        text = {
            Column(verticalArrangement = Arrangement.spacedBy(8.dp)) {
                Text("Nome do App: $nomeApp", style = MaterialTheme.typography.bodyMedium)
                Text("Criador: Kledson Alves", style = MaterialTheme.typography.bodyMedium)
                Text("Versão: $versionName", style = MaterialTheme.typography.bodyMedium)
                HorizontalDivider(modifier = Modifier.padding(vertical = 4.dp))
                Row(modifier = Modifier.fillMaxWidth(), horizontalArrangement = Arrangement.SpaceBetween, verticalAlignment = Alignment.CenterVertically) {
                    Text("Tel: 82 991489383", style = MaterialTheme.typography.bodyMedium, modifier = Modifier.weight(1f))
                    IconButton(onClick = { clipboard.setText(AnnotatedString("82991489383")); Toast.makeText(context, "Telefone copiado!", Toast.LENGTH_SHORT).show() }, modifier = Modifier.size(36.dp)) { IconeCopiarFolhas() }
                }
                Row(modifier = Modifier.fillMaxWidth(), horizontalArrangement = Arrangement.SpaceBetween, verticalAlignment = Alignment.CenterVertically) {
                    Text("Email: kledsonsalves@gmail.com", style = MaterialTheme.typography.bodyMedium, modifier = Modifier.weight(1f))
                    IconButton(onClick = { clipboard.setText(AnnotatedString("kledsonsalves@gmail.com")); Toast.makeText(context, "Email copiado!", Toast.LENGTH_SHORT).show() }, modifier = Modifier.size(36.dp)) { IconeCopiarFolhas() }
                }
            }
        },
        confirmButton = { TextButton(onClick = onDismiss) { Text("Fechar") } }
    )
}

@Composable
fun DialogConfiguracoesApp(
    residencialAtivo: String,
    estiloCartao: String,
    onEstiloCartaoAlterado: (String) -> Unit,
    onMudarResidencial: (String) -> Unit,
    onImagensAlteradas: () -> Unit = {},
    onDismiss: () -> Unit
) {
    val context = LocalContext.current
    val prefs = context.getSharedPreferences(PREFS_NAME, Context.MODE_PRIVATE)
    var temaAtual by remember { mutableStateOf(prefs.getString(PREF_TEMA, "escuro") ?: "escuro") }
    var mostrarPersonalizacao by remember { mutableStateOf(false) }
    var listaResidenciais by remember { mutableStateOf(carregarResidenciais(context)) }
    var editando by remember { mutableStateOf<ResidencialInfo?>(null) }
    var adicionando by remember { mutableStateOf(false) }
    var imagensDe by remember { mutableStateOf<ResidencialInfo?>(null) }

    if (mostrarPersonalizacao) {
        DialogPersonalizacaoCartao(
            estiloAtual = estiloCartao,
            onEscolher = { novoEstilo ->
                prefs.edit().putString(PREF_ESTILO_CARTAO, novoEstilo).apply()
                onEstiloCartaoAlterado(novoEstilo)
                mostrarPersonalizacao = false
            },
            onVoltarManual = { mostrarPersonalizacao = false }
        )
        return
    }

    imagensDe?.let { residencial ->
        DialogImagensApp(
            residencialId = residencial.id,
            onImagensAlteradas = {
                listaResidenciais = carregarResidenciais(context)
                onImagensAlteradas()
            },
            onDismiss = { imagensDe = null }
        )
        return
    }

    editando?.let { residencial ->
        DialogEditarResidencial(
            residencial = residencial,
            onSalvar = { nome, endereco ->
                atualizarResidencial(context, residencial.copy(nome = nome, endereco = endereco))
                listaResidenciais = carregarResidenciais(context)
                editando = null
                onImagensAlteradas()
            },
            onAbrirImagens = { imagensDe = residencial },
            onDismiss = { editando = null }
        )
        return
    }

    if (adicionando) {
        DialogNovoResidencial(
            onSalvar = { nome, endereco ->
                val novo = adicionarResidencial(context, nome, endereco)
                listaResidenciais = carregarResidenciais(context)
                prefs.edit().putString(PREF_RESIDENCIAL_ATIVO, novo.id).apply()
                onMudarResidencial(novo.id)
                adicionando = false
                editando = novo
                onImagensAlteradas()
            },
            onDismiss = { adicionando = false }
        )
        return
    }

    AlertDialog(
        onDismissRequest = onDismiss,
        title = { Text("Configurações do App", fontWeight = FontWeight.Bold) },
        text = {
            Column(
                verticalArrangement = Arrangement.spacedBy(12.dp),
                modifier = Modifier.fillMaxWidth().heightIn(max = 520.dp).verticalScroll(rememberScrollState())
            ) {
                Text("Selecione o Residencial Ativo:", style = MaterialTheme.typography.bodyMedium)

                val ativo = listaResidenciais.firstOrNull { it.id == residencialAtivo }
                val ordenados = listOfNotNull(ativo) + listaResidenciais.filter { it.id != residencialAtivo }

                if (listaResidenciais.size == 1 && ativo != null) {
                    Row(verticalAlignment = Alignment.CenterVertically, modifier = Modifier.fillMaxWidth()) {
                        Column(Modifier.weight(1f)) {
                            Text(ativo.nome, style = MaterialTheme.typography.bodyLarge)
                            if (ativo.endereco.isNotBlank()) {
                                Text(ativo.endereco, style = MaterialTheme.typography.labelSmall, color = MaterialTheme.colorScheme.secondary)
                            }
                        }
                        TextButton(onClick = { editando = ativo }) { Text("✏️", style = MaterialTheme.typography.titleMedium) }
                    }
                } else {
                    ordenados.forEach { residencial ->
                        val numero = listaResidenciais.indexOfFirst { it.id == residencial.id } + 1
                        Row(verticalAlignment = Alignment.CenterVertically, modifier = Modifier.fillMaxWidth()) {
                            RadioButton(
                                selected = residencialAtivo == residencial.id,
                                onClick = {
                                    onMudarResidencial(residencial.id)
                                    onDismiss()
                                }
                            )
                            Column(Modifier.weight(1f)) {
                                Text(
                                    "$numero - ${residencial.nome}" + if (residencial.id == residencialAtivo) "  (Ativo)" else "",
                                    style = MaterialTheme.typography.bodyLarge
                                )
                                if (residencial.endereco.isNotBlank()) {
                                    Text(residencial.endereco, style = MaterialTheme.typography.labelSmall, color = MaterialTheme.colorScheme.secondary)
                                }
                            }
                            TextButton(onClick = { editando = residencial }) { Text("✏️", style = MaterialTheme.typography.titleMedium) }
                        }
                    }
                }

                OutlinedButton(
                    onClick = { adicionando = true },
                    modifier = Modifier.fillMaxWidth()
                ) {
                    Text("+ Adicionar Novo Residencial")
                }

                HorizontalDivider(modifier = Modifier.padding(vertical = 8.dp))
                Text("Tema do App:", style = MaterialTheme.typography.bodyMedium)
                Row(verticalAlignment = Alignment.CenterVertically, modifier = Modifier.fillMaxWidth()) {
                    RadioButton(
                        selected = temaAtual == "escuro",
                        onClick = {
                            prefs.edit().putString(PREF_TEMA, "escuro").apply()
                            (context as? android.app.Activity)?.recreate()
                        }
                    )
                    Text("Tema Escuro", style = MaterialTheme.typography.bodyLarge)
                }
                Row(verticalAlignment = Alignment.CenterVertically, modifier = Modifier.fillMaxWidth()) {
                    RadioButton(
                        selected = temaAtual == "claro",
                        onClick = {
                            prefs.edit().putString(PREF_TEMA, "claro").apply()
                            (context as? android.app.Activity)?.recreate()
                        }
                    )
                    Text("Tema Claro", style = MaterialTheme.typography.bodyLarge)
                }
                HorizontalDivider(modifier = Modifier.padding(vertical = 8.dp))
                OutlinedButton(
                    onClick = { mostrarPersonalizacao = true },
                    modifier = Modifier.fillMaxWidth()
                ) {
                    Text("🎨 Personalização Cartão Inquilino")
                }
                Text(
                    "Estilo atual: ${estiloCartao.replaceFirstChar { it.uppercase() }}",
                    style = MaterialTheme.typography.labelSmall,
                    color = MaterialTheme.colorScheme.secondary
                )
            }
        },
        confirmButton = { TextButton(onClick = onDismiss) { Text("Fechar") } }
    )
}

@Composable
fun DialogNovoResidencial(
    onSalvar: (String, String) -> Unit,
    onDismiss: () -> Unit
) {
    var nome by remember { mutableStateOf("") }
    var endereco by remember { mutableStateOf("") }
    AlertDialog(
        onDismissRequest = onDismiss,
        title = { Text("Novo Residencial", fontWeight = FontWeight.Bold) },
        text = {
            Column(verticalArrangement = Arrangement.spacedBy(10.dp)) {
                OutlinedTextField(
                    value = nome,
                    onValueChange = { nome = it },
                    label = { Text("Nome do residencial *") },
                    singleLine = true,
                    modifier = Modifier.fillMaxWidth()
                )
                OutlinedTextField(
                    value = endereco,
                    onValueChange = { endereco = it },
                    label = { Text("Endereço / condomínio (opcional)") },
                    modifier = Modifier.fillMaxWidth()
                )
                Text("Depois de salvar, você poderá ajustar as imagens deste residencial.", style = MaterialTheme.typography.labelSmall, color = MaterialTheme.colorScheme.secondary)
            }
        },
        confirmButton = {
            Button(
                onClick = { if (nome.isNotBlank()) onSalvar(nome.trim(), endereco.trim()) },
                enabled = nome.isNotBlank()
            ) { Text("Salvar") }
        },
        dismissButton = { TextButton(onClick = onDismiss) { Text("Cancelar") } }
    )
}

@Composable
fun DialogEditarResidencial(
    residencial: ResidencialInfo,
    onSalvar: (String, String) -> Unit,
    onAbrirImagens: () -> Unit,
    onDismiss: () -> Unit
) {
    var nome by remember(residencial.id) { mutableStateOf(residencial.nome) }
    var endereco by remember(residencial.id) { mutableStateOf(residencial.endereco) }
    AlertDialog(
        onDismissRequest = onDismiss,
        title = { Text("Editar Residencial", fontWeight = FontWeight.Bold) },
        text = {
            Column(
                verticalArrangement = Arrangement.spacedBy(12.dp),
                modifier = Modifier.fillMaxWidth().heightIn(max = 520.dp).verticalScroll(rememberScrollState())
            ) {
                Text("Dados do Residencial", fontWeight = FontWeight.Bold)
                OutlinedTextField(
                    value = nome,
                    onValueChange = { nome = it },
                    label = { Text("Nome do residencial *") },
                    singleLine = true,
                    modifier = Modifier.fillMaxWidth()
                )
                OutlinedTextField(
                    value = endereco,
                    onValueChange = { endereco = it },
                    label = { Text("Endereço / condomínio") },
                    modifier = Modifier.fillMaxWidth()
                )
                HorizontalDivider()
                Text("Imagens do Residencial", fontWeight = FontWeight.Bold)
                Text("Fundo, logo inicial e logo de contrato, fatura e recibo.", style = MaterialTheme.typography.bodySmall)
                OutlinedButton(onClick = onAbrirImagens, modifier = Modifier.fillMaxWidth()) {
                    Text("🖼️ Gerenciar Imagens deste Residencial")
                }
                Text("As imagens são aplicadas imediatamente ao residencial.", style = MaterialTheme.typography.labelSmall, color = MaterialTheme.colorScheme.secondary)
            }
        },
        confirmButton = {
            Button(
                onClick = { if (nome.isNotBlank()) onSalvar(nome.trim(), endereco.trim()) },
                enabled = nome.isNotBlank()
            ) { Text("Salvar") }
        },
        dismissButton = { TextButton(onClick = onDismiss) { Text("Fechar") } }
    )
}

@Composable
fun DialogPersonalizacaoCartao(
    estiloAtual: String,
    onEscolher: (String) -> Unit,
    onVoltarManual: () -> Unit
) {
    var estiloSelecionado by remember { mutableStateOf(estiloAtual) }
    val opcoes = listOf(
        "padrao" to Pair("Padrão", "Visual suave com sombras e cores harmonizadas"),
        "minimalista" to Pair("Minimalista", "Sem sombras, bordas finas, visual clean"),
        "compacto" to Pair("Compacto", "Menos espaçamento, mais informações na tela"),
        "destaque" to Pair("Destaque Fatura", "Cartão da fatura com cor de fundo evidente"),
        "classico" to Pair("Clássico", "Bordas arredondadas menores, visual tradicional"),
        "moderno" to Pair("Moderno", "Bordas bem arredondadas e elevação suave")
    )
    AlertDialog(
        onDismissRequest = onVoltarManual,
        title = { Text("🎨 Personalização do Cartão", fontWeight = FontWeight.Bold) },
        text = {
            Column(
                modifier = Modifier.verticalScroll(rememberScrollState()),
                verticalArrangement = Arrangement.spacedBy(8.dp)
            ) {
                Text(
                    "Selecione um modelo e toque em 'Aplicar' para confirmar.",
                    style = MaterialTheme.typography.bodySmall,
                    color = MaterialTheme.colorScheme.onSurfaceVariant
                )
                opcoes.forEach { (chave, info) ->
                    val (titulo, descricao) = info
                    val isSelected = estiloSelecionado == chave
                    val p = obterPaletaCartao(chave)
                    Text(
                        text = if (isSelected) "✓ $titulo — $descricao" else "$titulo — $descricao",
                        style = MaterialTheme.typography.labelSmall,
                        fontWeight = if (isSelected) FontWeight.Bold else FontWeight.Normal,
                        color = if (isSelected) MaterialTheme.colorScheme.primary
                        else MaterialTheme.colorScheme.onSurfaceVariant
                    )
                    Card(
                        modifier = Modifier
                            .fillMaxWidth()
                            .border(if (isSelected) 3.dp else 1.5.dp, p.corBorda, p.formato)
                            .clickable { estiloSelecionado = chave },
                        shape = p.formato,
                        colors = CardDefaults.cardColors(containerColor = p.fundoCartao),
                        elevation = CardDefaults.cardElevation(defaultElevation = p.elevacao)
                    ) {
                        Column(
                            modifier = Modifier.padding(p.paddingInterno),
                            verticalArrangement = Arrangement.spacedBy(4.dp)
                        ) {
                            Row(
                                modifier = Modifier.fillMaxWidth(),
                                horizontalArrangement = Arrangement.SpaceBetween
                            ) {
                                Text("Kitnet 01 • João Silva", fontSize = 11.sp, fontWeight = FontWeight.Bold, color = p.corTitulo, maxLines = 1, overflow = TextOverflow.Ellipsis)
                                Text("Venc. Dia 02", fontSize = 10.sp, color = p.corFim)
                            }
                            Box(
                                modifier = Modifier
                                    .fillMaxWidth()
                                    .background(p.corCardInterno, RoundedCornerShape(4.dp))
                                    .padding(horizontal = 6.dp, vertical = 3.dp)
                            ) {
                                Text("Fatura • R$ 585,00", fontSize = 10.sp, fontWeight = FontWeight.SemiBold, color = p.corTextoInterno)
                            }
                            Row(
                                modifier = Modifier.fillMaxWidth(),
                                horizontalArrangement = Arrangement.spacedBy(4.dp)
                            ) {
                                Box(
                                    modifier = Modifier
                                        .weight(1f)
                                        .background(p.corBotaoFatura, RoundedCornerShape(4.dp))
                                        .padding(vertical = 3.dp),
                                    contentAlignment = Alignment.Center
                                ) {
                                    Text("Fatura", fontSize = 9.sp, color = p.corTextoBotaoFatura, fontWeight = FontWeight.Bold)
                                }
                                Box(
                                    modifier = Modifier
                                        .weight(1f)
                                        .background(p.corBotaoRecibo, RoundedCornerShape(4.dp))
                                        .padding(vertical = 3.dp),
                                    contentAlignment = Alignment.Center
                                ) {
                                    Text("Recibo", fontSize = 9.sp, color = p.corTextoBotaoRecibo, fontWeight = FontWeight.Bold)
                                }
                            }
                        }
                    }
                }
            }
        },
        confirmButton = {
            Button(
                onClick = { onEscolher(estiloSelecionado) },
                enabled = estiloSelecionado != estiloAtual
            ) { Text("Aplicar") }
        },
        dismissButton = {
            TextButton(onClick = onVoltarManual) { Text("Cancelar") }
        }
    )
}

@Composable
fun DialogImagensApp(
    residencialId: String,
    onImagensAlteradas: () -> Unit,
    onDismiss: () -> Unit
) {
    val context = LocalContext.current
    var tick by remember { mutableStateOf(0) }
    var chaveAlvo by remember { mutableStateOf<String?>(null) }

    val launcherGaleria = rememberLauncherForActivityResult(ActivityResultContracts.OpenDocument()) { uri ->
        val chave = chaveAlvo
        chaveAlvo = null
        if (uri != null && chave != null) {
            val ok = salvarImagemAppDaGaleria(context, uri, chave, residencialId)
            if (ok) {
                tick++
                onImagensAlteradas()
                Toast.makeText(context, "Imagem atualizada!", Toast.LENGTH_SHORT).show()
            } else {
                Toast.makeText(context, "Não foi possível carregar a imagem.", Toast.LENGTH_SHORT).show()
            }
        }
    }

    @Composable
    fun CardImagemApp(titulo: String, chave: String, drawablePadrao: String) {
        val bmp = remember(residencialId, chave, tick) {
            carregarBitmapImagemApp(context, chave, residencialId) ?: run {
                val nome = if (residencialId == RESIDENCIAL_LIMA) "${drawablePadrao}_lima" else drawablePadrao
                val res = context.resources.getIdentifier(nome, "drawable", context.packageName)
                if (res != 0) BitmapFactory.decodeResource(context.resources, res) else null
            }
        }
        val temCustom = remember(residencialId, chave, tick) {
            arquivoImagemApp(context, chave, residencialId).exists()
        }

        OutlinedCard(modifier = Modifier.fillMaxWidth()) {
            Column(Modifier.padding(10.dp), verticalArrangement = Arrangement.spacedBy(8.dp)) {
                Row(Modifier.fillMaxWidth(), horizontalArrangement = Arrangement.SpaceBetween, verticalAlignment = Alignment.CenterVertically) {
                    Text(titulo, fontWeight = FontWeight.Bold, style = MaterialTheme.typography.bodyMedium)
                    Text(
                        if (temCustom) "Personalizada" else "Padrão",
                        style = MaterialTheme.typography.labelSmall,
                        color = if (temCustom) MaterialTheme.colorScheme.primary else MaterialTheme.colorScheme.onSurfaceVariant
                    )
                }
                if (bmp != null) {
                    Image(
                        bitmap = bmp.asImageBitmap(),
                        contentDescription = titulo,
                        contentScale = ContentScale.Fit,
                        modifier = Modifier.fillMaxWidth().height(92.dp)
                    )
                }
                Row(Modifier.fillMaxWidth(), horizontalArrangement = Arrangement.spacedBy(8.dp)) {
                    OutlinedButton(
                        onClick = { chaveAlvo = chave; launcherGaleria.launch(arrayOf("image/*")) },
                        modifier = Modifier.weight(1f)
                    ) { Text("Galeria", style = MaterialTheme.typography.labelMedium) }
                    TextButton(
                        onClick = {
                            restaurarImagemAppPadrao(context, chave, residencialId)
                            tick++
                            onImagensAlteradas()
                            Toast.makeText(context, "Restaurado para o padrão.", Toast.LENGTH_SHORT).show()
                        },
                        enabled = temCustom
                    ) { Text("Restaurar padrão", style = MaterialTheme.typography.labelMedium) }
                }
            }
        }
    }

    AlertDialog(
        onDismissRequest = onDismiss,
        title = { Text("🖼️ Imagens do app", fontWeight = FontWeight.Bold) },
        text = {
            Column(
                modifier = Modifier.fillMaxWidth().heightIn(max = 480.dp).verticalScroll(rememberScrollState()),
                verticalArrangement = Arrangement.spacedBy(10.dp)
            ) {
                CardImagemApp("Imagem do Fundo", "fundo", "fundo_residencial")
                CardImagemApp("Logo Inicial", "logo_inicial", "logo_splash")
                CardImagemApp("Logo Contrato/Fatura/Recibo", "logo_doc", "logo_residencial")
                CardImagemApp("Assinatura do Locador (Recibo)", "assinatura", "assinatura_locador")

                OutlinedButton(
                    onClick = {
                        restaurarTodasImagensAppPadrao(context, residencialId)
                        tick++
                        onImagensAlteradas()
                        Toast.makeText(context, "Todas as imagens foram restauradas.", Toast.LENGTH_SHORT).show()
                    },
                    modifier = Modifier.fillMaxWidth(),
                    colors = ButtonDefaults.outlinedButtonColors(contentColor = MaterialTheme.colorScheme.error)
                ) {
                    Text("Restaurar tudo ao padrão")
                }
            }
        },
        confirmButton = { TextButton(onClick = onDismiss) { Text("Fechar") } }
    )
}

private fun pastaPublicidade(context: Context, residencialId: String): File =
    File(File(context.filesDir, PASTA_PUBLICIDADE), residencialId).apply { mkdirs() }

private fun listarMidiasPublicidade(context: Context, residencialId: String): List<File> =
    pastaPublicidade(context, residencialId).listFiles()
        ?.filter { it.isFile }
        ?.sortedByDescending { it.lastModified() }
        ?: emptyList()

private fun extensaoPorMimePublicidade(mime: String?): String = when {
    mime == null -> ""
    mime.contains("jpeg") -> "jpg"
    mime.contains("png") -> "png"
    mime.contains("webp") -> "webp"
    mime.contains("gif") -> "gif"
    mime.contains("mp4") -> "mp4"
    mime.contains("3gp") -> "3gp"
    mime.contains("quicktime") -> "mov"
    mime.contains("matroska") -> "mkv"
    mime.startsWith("image/") -> "jpg"
    mime.startsWith("video/") -> "mp4"
    else -> ""
}

private fun mimeDaMidiaPublicidade(arquivo: File): String {
    val ext = arquivo.extension.lowercase(Locale.ROOT)
    return when (ext) {
        "jpg", "jpeg" -> "image/jpeg"
        "png" -> "image/png"
        "webp" -> "image/webp"
        "gif" -> "image/gif"
        "mp4" -> "video/mp4"
        "3gp" -> "video/3gp"
        "mov" -> "video/quicktime"
        "mkv" -> "video/x-matroska"
        "webm" -> "video/webm"
        else -> MimeTypeMap.getSingleton().getMimeTypeFromExtension(ext) ?: "*/*"
    }
}

private fun ehVideoPublicidade(arquivo: File): Boolean =
    mimeDaMidiaPublicidade(arquivo).startsWith("video/") ||
        arquivo.extension.lowercase(Locale.ROOT) in listOf("mp4", "3gp", "mov", "mkv", "webm", "avi")

private fun copiarMidiaParaPublicidade(context: Context, uri: Uri, destinoPasta: File): File? {
    return try {
        destinoPasta.mkdirs()
        val nomeOriginal = context.contentResolver.query(uri, arrayOf(OpenableColumns.DISPLAY_NAME), null, null, null)?.use { cursor ->
            if (cursor.moveToFirst()) cursor.getString(0) else null
        } ?: "midia_${System.currentTimeMillis()}"
        val mime = context.contentResolver.getType(uri)
        val base = nomeOriginal.substringBeforeLast('.')
            .replace(Regex("[^a-zA-Z0-9_-]"), "_")
            .ifBlank { "midia_${System.currentTimeMillis()}" }
        val extOriginal = nomeOriginal.substringAfterLast('.', "").lowercase(Locale.ROOT)
        val ext = extOriginal.ifBlank { extensaoPorMimePublicidade(mime) }
        var nomeFinal = if (ext.isBlank()) base else "$base.$ext"
        if (File(destinoPasta, nomeFinal).exists()) {
            nomeFinal = if (ext.isBlank()) "${base}_${System.currentTimeMillis()}" else "${base}_${System.currentTimeMillis()}.$ext"
        }
        val destino = File(destinoPasta, nomeFinal)
        context.contentResolver.openInputStream(uri)?.use { input ->
            FileOutputStream(destino).use { output -> input.copyTo(output) }
        } ?: return null
        destino.takeIf { it.exists() && it.length() > 0L }
    } catch (_: Exception) { null }
}

private fun abrirMidiaPublicidade(context: Context, arquivo: File) {
    if (!arquivo.exists()) {
        Toast.makeText(context, "Arquivo não encontrado.", Toast.LENGTH_SHORT).show()
        return
    }
    try {
        val uri = FileProvider.getUriForFile(context, "${context.packageName}.fileprovider", arquivo)
        val intent = Intent(Intent.ACTION_VIEW).apply {
            setDataAndType(uri, mimeDaMidiaPublicidade(arquivo))
            addFlags(Intent.FLAG_GRANT_READ_URI_PERMISSION)
        }
        context.startActivity(Intent.createChooser(intent, "Abrir mídia"))
    } catch (_: Exception) {
        Toast.makeText(context, "Não foi possível abrir esta mídia.", Toast.LENGTH_SHORT).show()
    }
}

private fun compartilharMidiasPublicidade(context: Context, arquivos: List<File>) {
    val existentes = arquivos.filter { it.exists() }
    if (existentes.isEmpty()) {
        Toast.makeText(context, "Nenhuma mídia para compartilhar.", Toast.LENGTH_SHORT).show()
        return
    }
    try {
        val uris = existentes.map { FileProvider.getUriForFile(context, "${context.packageName}.fileprovider", it) }
        val tipos = existentes.map { mimeDaMidiaPublicidade(it) }
        val tipo = when {
            tipos.all { it.startsWith("image/") } -> "image/*"
            tipos.all { it.startsWith("video/") } -> "video/*"
            else -> "*/*"
        }
        val intent = if (uris.size == 1) {
            Intent(Intent.ACTION_SEND).apply {
                type = tipo
                putExtra(Intent.EXTRA_STREAM, uris.first())
            }
        } else {
            Intent(Intent.ACTION_SEND_MULTIPLE).apply {
                type = tipo
                putParcelableArrayListExtra(Intent.EXTRA_STREAM, ArrayList(uris))
            }
        }
        intent.clipData = ClipData.newUri(context.contentResolver, "Publicidade", uris.first()).apply {
            uris.drop(1).forEach { addItem(ClipData.Item(it)) }
        }
        intent.addFlags(Intent.FLAG_GRANT_READ_URI_PERMISSION)
        context.startActivity(Intent.createChooser(intent, "Compartilhar publicidade"))
    } catch (_: Exception) {
        Toast.makeText(context, "Não foi possível compartilhar. Verifique a configuração do FileProvider.", Toast.LENGTH_LONG).show()
    }
}

private fun carregarMiniaturaPublicidade(arquivo: File, maxDimensao: Int = 240): Bitmap? {
    return try {
        val opts = BitmapFactory.Options().apply { inJustDecodeBounds = true }
        BitmapFactory.decodeFile(arquivo.absolutePath, opts)
        if (opts.outWidth <= 0 || opts.outHeight <= 0) return null
        var sample = 1
        while ((opts.outWidth / sample) > maxDimensao || (opts.outHeight / sample) > maxDimensao) sample *= 2
        BitmapFactory.decodeFile(arquivo.absolutePath, BitmapFactory.Options().apply { inSampleSize = sample })
    } catch (_: Exception) { null }
}

@Composable
private fun MiniaturaPublicidade(arquivo: File) {
    if (ehVideoPublicidade(arquivo)) {
        Text("▶", fontSize = 26.sp, color = MaterialTheme.colorScheme.primary)
    } else {
        val bmp = remember(arquivo.absolutePath, arquivo.lastModified()) { carregarMiniaturaPublicidade(arquivo) }
        if (bmp != null) {
            Image(
                bitmap = bmp.asImageBitmap(),
                contentDescription = arquivo.name,
                contentScale = ContentScale.Crop,
                modifier = Modifier.fillMaxSize()
            )
        } else {
            Text("🖼️", fontSize = 24.sp)
        }
    }
}

@Composable
fun DialogPublicidade(residencialId: String, onDismiss: () -> Unit) {
    val context = LocalContext.current
    val clipboard = LocalClipboardManager.current
    val escopo = rememberCoroutineScope()
    val prefs = remember(context) { context.getSharedPreferences(PREFS_NAME, Context.MODE_PRIVATE) }
    val chaveLink = "$PREFIXO_PUBLICIDADE_INSTAGRAM$residencialId"
    var link by remember(residencialId) { mutableStateOf(prefs.getString(chaveLink, "") ?: "") }
    var arquivos by remember(residencialId) { mutableStateOf(listarMidiasPublicidade(context, residencialId)) }
    var selecionados by remember { mutableStateOf(setOf<String>()) }
    var importando by remember { mutableStateOf(false) }

    fun recarregar() {
        arquivos = listarMidiasPublicidade(context, residencialId)
        selecionados = emptySet()
    }

    val launcherImportar = rememberLauncherForActivityResult(ActivityResultContracts.GetMultipleContents()) { uris ->
        if (uris.isNotEmpty()) {
            escopo.launch {
                importando = true
                val pasta = pastaPublicidade(context, residencialId)
                val importados = withContext(Dispatchers.IO) {
                    uris.mapNotNull { copiarMidiaParaPublicidade(context, it, pasta) }.size
                }
                recarregar()
                importando = false
                Toast.makeText(
                    context,
                    if (importados > 0) "$importados mídia(s) importada(s)." else "Não foi possível importar as mídias.",
                    Toast.LENGTH_SHORT
                ).show()
            }
        }
    }

    AlertDialog(
        onDismissRequest = onDismiss,
        title = { Text("📣 Publicidade", fontWeight = FontWeight.Bold) },
        text = {
            LazyColumn(
                modifier = Modifier.fillMaxWidth().heightIn(max = 500.dp),
                verticalArrangement = Arrangement.spacedBy(10.dp)
            ) {
                item {
                    Text("Link do Instagram", fontWeight = FontWeight.Bold)
                    OutlinedTextField(
                        value = link,
                        onValueChange = {
                            link = it
                            prefs.edit().putString(chaveLink, it).apply()
                        },
                        label = { Text("https://instagram.com/...") },
                        singleLine = true,
                        modifier = Modifier.fillMaxWidth()
                    )
                }
                item {
                    OutlinedCard(modifier = Modifier.fillMaxWidth()) {
                        Column(Modifier.padding(12.dp), horizontalAlignment = Alignment.CenterHorizontally) {
                            Text("📷", fontSize = 46.sp)
                            Spacer(Modifier.height(8.dp))
                            Row(horizontalArrangement = Arrangement.spacedBy(8.dp)) {
                                OutlinedButton(
                                    onClick = {
                                        clipboard.setText(AnnotatedString(link.trim()))
                                        Toast.makeText(context, "Link copiado!", Toast.LENGTH_SHORT).show()
                                    },
                                    enabled = link.isNotBlank()
                                ) { Text("Copiar link") }
                                Button(
                                    onClick = {
                                        val intent = Intent(Intent.ACTION_SEND).apply {
                                            type = "text/plain"
                                            putExtra(Intent.EXTRA_TEXT, link.trim())
                                        }
                                        context.startActivity(Intent.createChooser(intent, "Compartilhar Instagram"))
                                    },
                                    enabled = link.isNotBlank()
                                ) { Text("Compartilhar") }
                            }
                        }
                    }
                }
                item {
                    Row(
                        Modifier.fillMaxWidth(),
                        horizontalArrangement = Arrangement.SpaceBetween,
                        verticalAlignment = Alignment.CenterVertically
                    ) {
                        Text("Galeria local", fontWeight = FontWeight.Bold)
                        Text(
                            "${arquivos.size} arquivo(s)",
                            style = MaterialTheme.typography.labelSmall,
                            color = MaterialTheme.colorScheme.onSurfaceVariant
                        )
                    }
                }
                item {
                    Row(Modifier.fillMaxWidth(), horizontalArrangement = Arrangement.spacedBy(8.dp)) {
                        Button(
                            onClick = { launcherImportar.launch("*/*") },
                            enabled = !importando,
                            modifier = Modifier.weight(1f)
                        ) { Text(if (importando) "Importando..." else "Importar mídias") }
                        OutlinedButton(
                            onClick = {
                                selecionados = if (selecionados.size == arquivos.size && arquivos.isNotEmpty()) {
                                    emptySet()
                                } else {
                                    arquivos.map { it.absolutePath }.toSet()
                                }
                            },
                            enabled = arquivos.isNotEmpty()
                        ) {
                            Text(if (selecionados.size == arquivos.size && arquivos.isNotEmpty()) "Limpar" else "Tudo")
                        }
                    }
                }
                if (arquivos.isEmpty()) {
                    item {
                        Text(
                            "Nenhuma foto ou vídeo adicionado.",
                            style = MaterialTheme.typography.bodySmall,
                            color = MaterialTheme.colorScheme.onSurfaceVariant
                        )
                    }
                } else {
                    items(arquivos, key = { it.absolutePath }) { arquivo ->
                        val marcado = arquivo.absolutePath in selecionados
                        OutlinedCard(
                            modifier = Modifier.fillMaxWidth().clickable {
                                selecionados = if (marcado) selecionados - arquivo.absolutePath else selecionados + arquivo.absolutePath
                            }
                        ) {
                            Row(
                                Modifier.fillMaxWidth().padding(8.dp),
                                verticalAlignment = Alignment.CenterVertically,
                                horizontalArrangement = Arrangement.spacedBy(8.dp)
                            ) {
                                Checkbox(
                                    checked = marcado,
                                    onCheckedChange = {
                                        selecionados = if (marcado) selecionados - arquivo.absolutePath else selecionados + arquivo.absolutePath
                                    }
                                )
                                Box(
                                    Modifier.size(58.dp).background(MaterialTheme.colorScheme.surfaceVariant, RoundedCornerShape(6.dp)),
                                    contentAlignment = Alignment.Center
                                ) {
                                    MiniaturaPublicidade(arquivo)
                                }
                                Column(Modifier.weight(1f)) {
                                    Text(
                                        arquivo.name,
                                        style = MaterialTheme.typography.bodySmall,
                                        maxLines = 1,
                                        overflow = TextOverflow.Ellipsis
                                    )
                                    Text(
                                        if (ehVideoPublicidade(arquivo)) "Vídeo" else "Foto",
                                        style = MaterialTheme.typography.labelSmall,
                                        color = MaterialTheme.colorScheme.onSurfaceVariant
                                    )
                                }
                                IconButton(onClick = { abrirMidiaPublicidade(context, arquivo) }, modifier = Modifier.size(36.dp)) {
                                    Text("👁️")
                                }
                                IconButton(onClick = { compartilharMidiasPublicidade(context, listOf(arquivo)) }, modifier = Modifier.size(36.dp)) {
                                    Text("📤")
                                }
                            }
                        }
                    }
                }
                if (selecionados.isNotEmpty()) {
                    item {
                        val selecionadosArquivos = arquivos.filter { it.absolutePath in selecionados }
                        Row(Modifier.fillMaxWidth(), horizontalArrangement = Arrangement.spacedBy(8.dp)) {
                            Button(
                                onClick = { compartilharMidiasPublicidade(context, selecionadosArquivos) },
                                modifier = Modifier.weight(1f)
                            ) { Text("Compartilhar (${selecionadosArquivos.size})") }
                            OutlinedButton(
                                onClick = {
                                    selecionadosArquivos.forEach { it.delete() }
                                    recarregar()
                                    Toast.makeText(context, "Mídia(s) excluída(s).", Toast.LENGTH_SHORT).show()
                                },
                                colors = ButtonDefaults.outlinedButtonColors(contentColor = MaterialTheme.colorScheme.error)
                            ) { Text("Excluir") }
                        }
                    }
                }
            }
        },
        confirmButton = { TextButton(onClick = onDismiss) { Text("Fechar") } }
    )
}

@Composable
fun DialogBackupCompleto(
    onDismiss: () -> Unit,
    onRestore: () -> Unit,
    onShare: () -> Unit,
    onBackupLocal: () -> Unit
) {
    AlertDialog(
        onDismissRequest = onDismiss,
        title = { Text("Backup", fontWeight = FontWeight.Bold) },
        text = {
            Column(verticalArrangement = Arrangement.spacedBy(12.dp)) {
                Text("Um único backup reúne todos os residenciais, unidades, contratos, documentos, despesas e configurações do app.", style = MaterialTheme.typography.bodyMedium)
                Button(onClick = onBackupLocal, modifier = Modifier.fillMaxWidth()) { Text("Backup completo (todos os residenciais)") }
                OutlinedButton(onClick = onShare, modifier = Modifier.fillMaxWidth()) { Text("Compartilhar Backup Completo") }
                HorizontalDivider()
                OutlinedButton(onClick = onRestore, modifier = Modifier.fillMaxWidth()) { Text("Restaurar Backup (.zip)") }
                Text("Também é possível restaurar backups antigos do Lara, do Lima e backups anteriores à unificação.", style = MaterialTheme.typography.labelSmall, color = MaterialTheme.colorScheme.secondary)
                Text("O backup automático diário é salvo de forma silenciosa na pasta Downloads do celular.", style = MaterialTheme.typography.labelSmall, color = MaterialTheme.colorScheme.secondary)
            }
        },
        confirmButton = { TextButton(onClick = onDismiss) { Text("Fechar") } }
    )
}

@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun DialogNovaDespesa(
    mesPadrao: String,
    despesaExistente: Despesa? = null,
    onDismiss: () -> Unit,
    onSalvar: (String, String, String, String, String) -> Unit
) {
    var data by remember { mutableStateOf(despesaExistente?.data ?: "") }
    var descricao by remember { mutableStateOf(despesaExistente?.descricao ?: "") }
    var valor by remember { mutableStateOf(despesaExistente?.let { formatarNumeroSemVirgulaPonto(it.valor) } ?: "") }
    var referencia by remember { mutableStateOf(despesaExistente?.mesReferencia ?: mesPadrao) }
    var destino by remember { mutableStateOf(despesaExistente?.destino ?: OPCOES_DESTINO_DESPESA.first()) }
    var menuDestinoAberto by remember { mutableStateOf(false) }

    AlertDialog(
        onDismissRequest = onDismiss,
        title = { Text(if (despesaExistente == null) "Nova Despesa" else "Editar Despesa", fontWeight = FontWeight.Bold) },
        text = {
            Column(verticalArrangement = Arrangement.spacedBy(8.dp)) {
                OutlinedTextField(data, { data = it }, label = { Text("Data (ex: 07.12)") }, singleLine = true)
                OutlinedTextField(descricao, { descricao = it }, label = { Text("Descrição (ex: Água)") }, singleLine = true)
                OutlinedTextField(valor, { valor = it }, label = { Text("Valor (R$)") }, keyboardOptions = KeyboardOptions(keyboardType = KeyboardType.Decimal), singleLine = true)
                OutlinedTextField(referencia, { referencia = it }, label = { Text("Mês de Referência") }, singleLine = true)
                ExposedDropdownMenuBox(expanded = menuDestinoAberto, onExpandedChange = { menuDestinoAberto = !menuDestinoAberto }) {
                    OutlinedTextField(
                        value = destino,
                        onValueChange = {},
                        readOnly = true,
                        label = { Text("Destino") },
                        trailingIcon = { ExposedDropdownMenuDefaults.TrailingIcon(expanded = menuDestinoAberto) },
                        modifier = Modifier.menuAnchor().fillMaxWidth()
                    )
                    ExposedDropdownMenuBox(
                        expanded = menuDestinoAberto,
                        onExpandedChange = { menuDestinoAberto = it }
                    ) {
                        OutlinedTextField(
                            value = destino,
                            onValueChange = { destino = it },
                            readOnly = false,
                            singleLine = true,
                            label = { Text("Destino") },
                            trailingIcon = {
                                ExposedDropdownMenuDefaults.TrailingIcon(expanded = menuDestinoAberto)
                            },
                            modifier = Modifier.menuAnchor().fillMaxWidth()
                        )
                        ExposedDropdownMenu(
                            expanded = menuDestinoAberto,
                            onDismissRequest = { menuDestinoAberto = false }
                        ) {
                            OPCOES_DESTINO_DESPESA.forEach { item ->
                                DropdownMenuItem(
                                    text = { Text(item) },
                                    onClick = {
                                        destino = item
                                        menuDestinoAberto = false
                                    }
                                )
                            }
                        }
                    }
                }
            }
        },
        confirmButton = {
            Button({
                if (data.isNotBlank() && descricao.isNotBlank() && valor.isNotBlank()) {
                    onSalvar(data, descricao, valor, referencia, destino)
                }
            }) { Text("Salvar") }
        },
        dismissButton = { TextButton(onClick = onDismiss) { Text("Cancelar") } }
    )
}

@Composable
fun DialogContatoLocatario(
    unidade: UnidadeResidencial,
    onDismiss: () -> Unit
) {
    val context = LocalContext.current
    val clipboard = LocalClipboardManager.current
    var contatos by remember(unidade.id) { mutableStateOf(carregarContatosUnidade(context, unidade)) }
    var editandoItem by remember { mutableStateOf<ContatoLocatarioItem?>(null) }
    var mostrandoNovo by remember { mutableStateOf(false) }
    var nomeInput by remember { mutableStateOf("") }
    var telefoneInput by remember { mutableStateOf("") }

    if (mostrandoNovo || editandoItem != null) {
        val ehEdicao = editandoItem != null
        AlertDialog(
            onDismissRequest = { mostrandoNovo = false; editandoItem = null },
            title = { Text(if (ehEdicao) "Editar contato" else "Novo contato", fontWeight = FontWeight.Bold) },
            text = {
                Column(verticalArrangement = Arrangement.spacedBy(8.dp)) {
                    OutlinedTextField(
                        value = nomeInput,
                        onValueChange = { nomeInput = it },
                        label = { Text("Nome do contato") },
                        singleLine = true,
                        modifier = Modifier.fillMaxWidth()
                    )
                    OutlinedTextField(
                        value = telefoneInput,
                        onValueChange = { telefoneInput = it },
                        label = { Text("Telefone / WhatsApp") },
                        keyboardOptions = KeyboardOptions(keyboardType = KeyboardType.Phone),
                        singleLine = true,
                        modifier = Modifier.fillMaxWidth()
                    )
                }
            },
            confirmButton = {
                Button(onClick = {
                    val nomeLimpo = nomeInput.trim().ifBlank { "Contato" }
                    val telLimpo = telefoneInput.trim()
                    if (telLimpo.isBlank()) {
                        Toast.makeText(context, "Informe o telefone.", Toast.LENGTH_SHORT).show()
                        return@Button
                    }
                    val atualizada = if (ehEdicao) {
                        val alvo = editandoItem!!
                        contatos.map { if (it.id == alvo.id) it.copy(nome = nomeLimpo, telefone = telLimpo) else it }
                    } else {
                        contatos + ContatoLocatarioItem(nome = nomeLimpo, telefone = telLimpo)
                    }
                    contatos = atualizada
                    salvarContatosUnidade(context, unidade.id, atualizada)
                    mostrandoNovo = false
                    editandoItem = null
                }) { Text("Salvar") }
            },
            dismissButton = {
                TextButton(onClick = { mostrandoNovo = false; editandoItem = null }) { Text("Cancelar") }
            }
        )
        return
    }

    AlertDialog(
        onDismissRequest = onDismiss,
        title = { Text("Contato do Locatário", fontWeight = FontWeight.Bold) },
        text = {
            Column(verticalArrangement = Arrangement.spacedBy(10.dp)) {
                Text("${unidade.imovel} • ${unidade.locatario}", style = MaterialTheme.typography.bodyMedium, fontWeight = FontWeight.SemiBold)

                if (contatos.isEmpty()) {
                    Text("Nenhum contato cadastrado.", style = MaterialTheme.typography.bodySmall, color = MaterialTheme.colorScheme.onSurfaceVariant)
                } else {
                    LazyColumn(
                        modifier = Modifier.fillMaxWidth().heightIn(max = 300.dp),
                        verticalArrangement = Arrangement.spacedBy(8.dp)
                    ) {
                        items(contatos, key = { it.id }) { item ->
                            OutlinedCard(modifier = Modifier.fillMaxWidth()) {
                                Row(
                                    modifier = Modifier.fillMaxWidth().padding(horizontal = 12.dp, vertical = 8.dp),
                                    horizontalArrangement = Arrangement.SpaceBetween,
                                    verticalAlignment = Alignment.CenterVertically
                                ) {
                                    Column(
                                        modifier = Modifier.weight(1f).clickable { abrirWhatsAppContato(context, item.telefone) }
                                    ) {
                                        Text(item.nome, style = MaterialTheme.typography.bodyMedium, fontWeight = FontWeight.Bold)
                                        Text(item.telefone, style = MaterialTheme.typography.titleSmall, color = MaterialTheme.colorScheme.primary)
                                    }
                                    IconButton(
                                        onClick = {
                                            clipboard.setText(AnnotatedString(item.telefone))
                                            Toast.makeText(context, "Copiado!", Toast.LENGTH_SHORT).show()
                                        },
                                        modifier = Modifier.size(36.dp)
                                    ) { IconeCopiarFolhas() }
                                    IconButton(
                                        onClick = {
                                            editandoItem = item
                                            nomeInput = item.nome
                                            telefoneInput = item.telefone
                                        },
                                        modifier = Modifier.size(36.dp)
                                    ) { Text("✏️") }
                                }
                            }
                        }
                    }
                }

                Box(modifier = Modifier.fillMaxWidth(), contentAlignment = Alignment.Center) {
                    FilledTonalButton(onClick = {
                        editandoItem = null
                        nomeInput = ""
                        telefoneInput = ""
                        mostrandoNovo = true
                    }) { Text("+") }
                }
            }
        },
        confirmButton = { TextButton(onClick = onDismiss) { Text("Fechar") } }
    )
}
@Composable
fun DialogHistoricoPagamentos(
    unidade: UnidadeResidencial,
    registros: List<RegistroPagamento>,
    temComprovanteCaucao: Boolean = false,
    onAnexarComprovanteCaucao: () -> Unit = {},
    onVisualizarComprovanteCaucao: () -> Unit = {},
    onCompartilharComprovanteCaucao: () -> Unit = {},
    onDismiss: () -> Unit
) {
    val context = LocalContext.current
    var menuComprovanteAberto by remember { mutableStateOf(false) }

    AlertDialog(
        onDismissRequest = onDismiss,
        title = { Text("📜 Histórico de Pagamentos", fontWeight = FontWeight.Bold) },
        text = {
            Column(verticalArrangement = Arrangement.spacedBy(8.dp)) {
                Text(
                    "${unidade.imovel} • ${unidade.locatario}",
                    style = MaterialTheme.typography.bodyMedium,
                    fontWeight = FontWeight.SemiBold
                )
                if (unidade.valorCaucao > 0.0) {
                    Row(
                        modifier = Modifier.fillMaxWidth(),
                        horizontalArrangement = Arrangement.SpaceBetween,
                        verticalAlignment = Alignment.CenterVertically
                    ) {
                        Text(
                            "Caução: ${formatarMoeda(unidade.valorCaucao)}",
                            style = MaterialTheme.typography.bodySmall,
                            fontWeight = FontWeight.SemiBold,
                            color = MaterialTheme.colorScheme.secondary
                        )
                        Box {
                            OutlinedButton(
                                onClick = { menuComprovanteAberto = true },
                                contentPadding = PaddingValues(horizontal = 8.dp, vertical = 4.dp)
                            ) {
                                Text("Comprovante Caução ▾", style = MaterialTheme.typography.labelSmall)
                            }
                            DropdownMenu(
                                expanded = menuComprovanteAberto,
                                onDismissRequest = { menuComprovanteAberto = false }
                            ) {
                                DropdownMenuItem(
                                    text = {
                                        Text(
                                            if (temComprovanteCaucao) "Substituir comprovante"
                                            else "Anexar comprovante"
                                        )
                                    },
                                    onClick = {
                                        menuComprovanteAberto = false
                                        onAnexarComprovanteCaucao()
                                    }
                                )
                                DropdownMenuItem(
                                    text = { Text("Visualizar comprovante") },
                                    onClick = {
                                        menuComprovanteAberto = false
                                        if (temComprovanteCaucao) onVisualizarComprovanteCaucao()
                                        else Toast.makeText(context, "Nenhum comprovante anexado.", Toast.LENGTH_SHORT).show()
                                    }
                                )
                                DropdownMenuItem(
                                    text = { Text("Compartilhar comprovante") },
                                    onClick = {
                                        menuComprovanteAberto = false
                                        if (temComprovanteCaucao) onCompartilharComprovanteCaucao()
                                        else Toast.makeText(context, "Nenhum comprovante anexado.", Toast.LENGTH_SHORT).show()
                                    }
                                )
                            }
                        }
                    }
                }
                if (registros.isEmpty()) {
                    Box(Modifier.fillMaxWidth().padding(16.dp), contentAlignment = Alignment.Center) {
                        Text("Nenhum pagamento registrado ainda.", style = MaterialTheme.typography.bodySmall)
                    }
                } else {
                    LazyColumn(
                        Modifier.fillMaxWidth().heightIn(max = 360.dp),
                        verticalArrangement = Arrangement.spacedBy(6.dp)
                    ) {
                        items(registros) { r ->
                            val corStatus = if (r.status == "PAGO") ComposeColor(0xFF2E7D32) else ComposeColor(0xFFB3261E)
                            val icone = if (r.status == "PAGO") "✅" else "⚠️"
                            OutlinedCard(Modifier.fillMaxWidth()) {
                                Row(
                                    Modifier.fillMaxWidth().padding(10.dp),
                                    horizontalArrangement = Arrangement.SpaceBetween,
                                    verticalAlignment = Alignment.CenterVertically
                                ) {
                                    Column(Modifier.weight(1f)) {
                                        Text(r.mesReferencia, fontWeight = FontWeight.Bold, style = MaterialTheme.typography.bodyMedium)
                                        if (r.dataPagamento.isNotBlank()) {
                                            Text(
                                                "Pago em: ${r.dataPagamento}",
                                                style = MaterialTheme.typography.labelSmall,
                                                color = MaterialTheme.colorScheme.onSurfaceVariant
                                            )
                                        }
                                    }
                                    Column(horizontalAlignment = Alignment.End) {
                                        Text(formatarMoeda(r.valor), fontWeight = FontWeight.SemiBold, style = MaterialTheme.typography.bodyMedium)
                                        Text("$icone ${r.status}", style = MaterialTheme.typography.labelSmall, color = corStatus, fontWeight = FontWeight.Bold)
                                    }
                                }
                            }
                        }
                    }
                }
            }
        },
        confirmButton = { TextButton(onClick = onDismiss) { Text("Fechar") } }
    )
}

class LeituraEnergiaReceiver : BroadcastReceiver() {
    override fun onReceive(context: Context, intent: Intent) {
        criarCanaisNotificacao(context)
        val unidadeId = intent.getStringExtra(EXTRA_UNIDADE_ID) ?: ""
        val imovel = intent.getStringExtra(EXTRA_IMOVEL) ?: "Unidade"
        val locatario = intent.getStringExtra(EXTRA_LOCATARIO) ?: ""
        val dataRef = intent.getStringExtra(EXTRA_DATA_REFERENCIA) ?: dataHojeFormatada()
        val tipo = intent.getStringExtra(EXTRA_TIPO_NOTIFICACAO) ?: TIPO_NOTIF_LEITURA

        val abrirAppIntent = Intent(context, MainActivity::class.java).apply {
            flags = Intent.FLAG_ACTIVITY_NEW_TASK or Intent.FLAG_ACTIVITY_CLEAR_TOP
            putExtra(EXTRA_UNIDADE_ID, unidadeId)
        }

        if (tipo == TIPO_NOTIF_LEMBRETE) {
            enviarLembretesDiarios(context)
            agendarProximoLembreteDiario(context)
            return
        }

        val ehVencimento = tipo == TIPO_NOTIF_VENCIMENTO
        val requestCode = requestCodeNotificacao(unidadeId, tipo)
        val pendingIntent = PendingIntent.getActivity(context, requestCode, abrirAppIntent, PendingIntent.FLAG_UPDATE_CURRENT or PendingIntent.FLAG_IMMUTABLE)
        val canalId = if (ehVencimento) CANAL_VENCIMENTO_ID else CANAL_LEITURA_ID
        val tituloNotificacao = if (ehVencimento) "Vencimento do Inquilino • $imovel" else "Leitura de Consumo • $imovel"
        val textoNotificacao = if (ehVencimento) {
            if (locatario.isNotBlank()) "Hoje ($dataRef) é o dia de vencimento do inquilino $locatario ($imovel)." else "Hoje ($dataRef) é o dia de vencimento do inquilino de $imovel."
        } else {
            if (locatario.isNotBlank()) "Hoje ($dataRef) é dia de fazer a leitura do consumo de energia de $imovel ($locatario)." else "Hoje ($dataRef) é dia de fazer a leitura do consumo de energia de $imovel."
        }
        val notificacao = NotificationCompat.Builder(context, canalId)
            .setSmallIcon(android.R.drawable.ic_dialog_info)
            .setContentTitle(tituloNotificacao)
            .setContentText(textoNotificacao)
            .setStyle(NotificationCompat.BigTextStyle().bigText(textoNotificacao))
            .setPriority(NotificationCompat.PRIORITY_HIGH)
            .setAutoCancel(true)
            .setContentIntent(pendingIntent)
            .build()
        val podeNotificar = Build.VERSION.SDK_INT < Build.VERSION_CODES.TIRAMISU || ContextCompat.checkSelfPermission(context, Manifest.permission.POST_NOTIFICATIONS) == PackageManager.PERMISSION_GRANTED
        if (podeNotificar) {
            try { NotificationManagerCompat.from(context).notify(requestCode, notificacao) } catch (_: SecurityException) {}
        }
        if (unidadeId.isNotBlank()) {
            val unidades = carregarUnidades(context)
            val unidade = unidades.firstOrNull { it.id == unidadeId }
            if (unidade != null) agendarNotificacoesUnidade(context, unidade)
        }
    }
}

private fun enviarLembretesDiarios(context: Context) {
    val unidades = carregarUnidades(context)
    val faturas = carregarFaturasFechadas(context)
    val hoje = Date()
    val sdf = SimpleDateFormat("dd/MM/yyyy", Locale("pt", "BR"))
    unidades.forEach { unidade ->
        val fatura = faturas[unidade.id] ?: return@forEach
        if (fatura.pago) return@forEach
        val dataVencStr = calcularDataVencimentoInquilino(unidade.vencimentoTexto)
        val dataVenc = try { sdf.parse(dataVencStr) } catch (_: Exception) { null } ?: return@forEach
        val dias = TimeUnit.MILLISECONDS.toDays(dataVenc.time - hoje.time)
        if (dias < 0) return@forEach
        val msg = if (dias == 0L) "Hoje é o dia de vencimento da Fatura da ${unidade.imovel}!"
        else "Faltam $dias dias para o vencimento da Fatura da ${unidade.imovel}"
        val abrirAppIntent = Intent(context, MainActivity::class.java).apply {
            flags = Intent.FLAG_ACTIVITY_NEW_TASK or Intent.FLAG_ACTIVITY_CLEAR_TOP
            putExtra(EXTRA_UNIDADE_ID, unidade.id)
        }
        val requestCode = requestCodeNotificacao(unidade.id, TIPO_NOTIF_LEMBRETE)
        val pendingIntent = PendingIntent.getActivity(context, requestCode, abrirAppIntent, PendingIntent.FLAG_UPDATE_CURRENT or PendingIntent.FLAG_IMMUTABLE)
        val notificacao = NotificationCompat.Builder(context, CANAL_LEMBRETE_ID)
            .setSmallIcon(android.R.drawable.ic_dialog_info)
            .setContentTitle("💰 Lembrete de Vencimento • ${unidade.imovel}")
            .setContentText(msg)
            .setStyle(NotificationCompat.BigTextStyle().bigText(msg))
            .setPriority(NotificationCompat.PRIORITY_HIGH)
            .setAutoCancel(true)
            .setContentIntent(pendingIntent)
            .build()
        val podeNotificar = Build.VERSION.SDK_INT < Build.VERSION_CODES.TIRAMISU || ContextCompat.checkSelfPermission(context, Manifest.permission.POST_NOTIFICATIONS) == PackageManager.PERMISSION_GRANTED
        if (podeNotificar) {
            try { NotificationManagerCompat.from(context).notify(requestCode, notificacao) } catch (_: SecurityException) {}
        }
    }
}

private fun agendarProximoLembreteDiario(context: Context) {
    val alarmManager = context.getSystemService(Context.ALARM_SERVICE) as? AlarmManager ?: return
    val cal = Calendar.getInstance().apply {
        add(Calendar.DAY_OF_MONTH, 1)
        set(Calendar.HOUR_OF_DAY, 8)
        set(Calendar.MINUTE, 0)
        set(Calendar.SECOND, 0)
        set(Calendar.MILLISECOND, 0)
    }
    val intent = Intent(context, LeituraEnergiaReceiver::class.java).apply {
        putExtra(EXTRA_TIPO_NOTIFICACAO, TIPO_NOTIF_LEMBRETE)
    }
    val requestCode = "LEMBRETE_DIARIO_GLOBAL".hashCode() and 0x7FFFFFFF
    val pendingIntent = PendingIntent.getBroadcast(context, requestCode, intent, PendingIntent.FLAG_UPDATE_CURRENT or PendingIntent.FLAG_IMMUTABLE)
    try {
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.S && alarmManager.canScheduleExactAlarms()) {
            alarmManager.setExactAndAllowWhileIdle(AlarmManager.RTC_WAKEUP, cal.timeInMillis, pendingIntent)
        } else {
            alarmManager.setAndAllowWhileIdle(AlarmManager.RTC_WAKEUP, cal.timeInMillis, pendingIntent)
        }
    } catch (_: SecurityException) {
        alarmManager.setAndAllowWhileIdle(AlarmManager.RTC_WAKEUP, cal.timeInMillis, pendingIntent)
    }
}

fun criarCanaisNotificacao(context: Context) {
    if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {
        val manager = context.getSystemService(Context.NOTIFICATION_SERVICE) as NotificationManager
        val canalLeitura = NotificationChannel(CANAL_LEITURA_ID, "Leitura de Energia", NotificationManager.IMPORTANCE_HIGH).apply { description = "Avisos no dia de fazer a leitura do consumo de energia das unidades." }
        val canalVencimento = NotificationChannel(CANAL_VENCIMENTO_ID, "Vencimento do Inquilino", NotificationManager.IMPORTANCE_HIGH).apply { description = "Avisos na data de vencimento mensal do inquilino." }
        val canalLembrete = NotificationChannel(CANAL_LEMBRETE_ID, "Lembrete Diário de Vencimento", NotificationManager.IMPORTANCE_HIGH).apply { description = "Aviso diário (8h) sobre faturas em aberto próximas do vencimento." }
        manager.createNotificationChannel(canalLeitura)
        manager.createNotificationChannel(canalVencimento)
        manager.createNotificationChannel(canalLembrete)
    }
}

private fun requestCodeNotificacao(unidadeId: String, tipo: String): Int = ("${unidadeId}_$tipo".hashCode() and 0x7FFFFFFF)

fun extrairDiaVencimento(vencimentoTexto: String): Int {
    val matchDia = Regex("""\b(\d{1,2})\b""").find(vencimentoTexto)
    return matchDia?.groupValues?.get(1)?.toIntOrNull()?.coerceIn(1, 31) ?: 99
}

fun calcularProximoHorarioLeituraEnergia(dataLeituraTexto: String, vencimentoTexto: String, agora: Date = Date()): Calendar? {
    val sdf = SimpleDateFormat("dd/MM/yyyy", Locale("pt", "BR"))
    if (dataLeituraTexto.isNotBlank()) {
        try {
            val dataEspecifica = sdf.parse(dataLeituraTexto)
            if (dataEspecifica != null) {
                val cal = Calendar.getInstance().apply {
                    time = dataEspecifica
                    set(Calendar.HOUR_OF_DAY, 8)
                    set(Calendar.MINUTE, 0)
                }
                if (cal.timeInMillis > agora.time) return cal
                val diaEspecifico = cal.get(Calendar.DAY_OF_MONTH)
                for (offsetMes in 1..14) {
                    val calFuturo = Calendar.getInstance().apply {
                        time = agora
                        set(Calendar.DAY_OF_MONTH, 1)
                        add(Calendar.MONTH, offsetMes)
                        val maxDia = getActualMaximum(Calendar.DAY_OF_MONTH)
                        set(Calendar.DAY_OF_MONTH, diaEspecifico.coerceAtMost(maxDia))
                        set(Calendar.HOUR_OF_DAY, 8)
                        set(Calendar.MINUTE, 0)
                    }
                    if (calFuturo.timeInMillis > agora.time) return calFuturo
                }
            }
        } catch (_: Exception) {}
    }
    val diaVencimento = extrairDiaVencimento(vencimentoTexto)
    if (diaVencimento !in 1..31) return null
    for (offsetMes in 0..14) {
        val calVenc = Calendar.getInstance().apply {
            time = agora
            set(Calendar.DAY_OF_MONTH, 1)
            add(Calendar.MONTH, offsetMes)
            val maxDia = getActualMaximum(Calendar.DAY_OF_MONTH)
            set(Calendar.DAY_OF_MONTH, diaVencimento.coerceAtMost(maxDia))
        }
        val calLeitura = (calVenc.clone() as Calendar).apply {
            add(Calendar.DAY_OF_MONTH, -5)
            set(Calendar.HOUR_OF_DAY, 8)
            set(Calendar.MINUTE, 0)
            set(Calendar.SECOND, 0)
            set(Calendar.MILLISECOND, 0)
        }
        if (calLeitura.timeInMillis > agora.time) return calLeitura
    }
    return null
}

fun calcularProximoHorarioVencimentoInquilino(vencimentoTexto: String, agora: Date = Date()): Calendar? {
    val diaVencimento = extrairDiaVencimento(vencimentoTexto)
    if (diaVencimento !in 1..31) return null
    for (offsetMes in 0..14) {
        val calVenc = Calendar.getInstance().apply {
            time = agora
            set(Calendar.DAY_OF_MONTH, 1)
            add(Calendar.MONTH, offsetMes)
            val maxDia = getActualMaximum(Calendar.DAY_OF_MONTH)
            set(Calendar.DAY_OF_MONTH, diaVencimento.coerceAtMost(maxDia))
            set(Calendar.HOUR_OF_DAY, 8)
            set(Calendar.MINUTE, 0)
            set(Calendar.SECOND, 0)
            set(Calendar.MILLISECOND, 0)
        }
        if (calVenc.timeInMillis > agora.time) return calVenc
    }
    return null
}

fun calcularDataLeituraEnergia(dataLeituraManual: String, vencimentoTexto: String, dataBase: Date = Date()): String {
    if (dataLeituraManual.isNotBlank()) return dataLeituraManual
    val proximo = calcularProximoHorarioLeituraEnergia("", vencimentoTexto, dataBase)
    if (proximo != null) return SimpleDateFormat("dd/MM/yyyy", Locale("pt", "BR")).format(proximo.time)
    val diaVencimento = extrairDiaVencimento(vencimentoTexto)
    if (diaVencimento !in 1..31) return "A definir"
    val calVenc = Calendar.getInstance().apply {
        time = dataBase
        val maxDiaMes = getActualMaximum(Calendar.DAY_OF_MONTH)
        set(Calendar.DAY_OF_MONTH, diaVencimento.coerceAtMost(maxDiaMes))
    }
    val calLeitura = (calVenc.clone() as Calendar).apply { add(Calendar.DAY_OF_MONTH, -5) }
    return SimpleDateFormat("dd/MM/yyyy", Locale("pt", "BR")).format(calLeitura.time)
}

fun calcularDataVencimentoInquilino(vencimentoTexto: String, dataBase: Date = Date()): String {
    val proximo = calcularProximoHorarioVencimentoInquilino(vencimentoTexto, dataBase)
    if (proximo != null) return SimpleDateFormat("dd/MM/yyyy", Locale("pt", "BR")).format(proximo.time)
    val diaVencimento = extrairDiaVencimento(vencimentoTexto)
    if (diaVencimento !in 1..31) return "A definir"
    val calVenc = Calendar.getInstance().apply {
        time = dataBase
        val maxDiaMes = getActualMaximum(Calendar.DAY_OF_MONTH)
        set(Calendar.DAY_OF_MONTH, diaVencimento.coerceAtMost(maxDiaMes))
    }
    return SimpleDateFormat("dd/MM/yyyy", Locale("pt", "BR")).format(calVenc.time)
}

private fun agendarAlarmeUnico(context: Context, unidade: UnidadeResidencial, tipo: String, horario: Calendar) {
    val alarmManager = context.getSystemService(Context.ALARM_SERVICE) as? AlarmManager ?: return
    val dataFmt = SimpleDateFormat("dd/MM/yyyy", Locale("pt", "BR")).format(horario.time)
    val intent = Intent(context, LeituraEnergiaReceiver::class.java).apply {
        putExtra(EXTRA_UNIDADE_ID, unidade.id)
        putExtra(EXTRA_IMOVEL, unidade.imovel)
        putExtra(EXTRA_LOCATARIO, unidade.locatario)
        putExtra(EXTRA_DATA_REFERENCIA, dataFmt)
        putExtra(EXTRA_TIPO_NOTIFICACAO, tipo)
    }
    val requestCode = requestCodeNotificacao(unidade.id, tipo)
    val pendingIntent = PendingIntent.getBroadcast(context, requestCode, intent, PendingIntent.FLAG_UPDATE_CURRENT or PendingIntent.FLAG_IMMUTABLE)
    try {
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.S) {
            if (alarmManager.canScheduleExactAlarms()) {
                alarmManager.setExactAndAllowWhileIdle(AlarmManager.RTC_WAKEUP, horario.timeInMillis, pendingIntent)
            } else {
                alarmManager.setAndAllowWhileIdle(AlarmManager.RTC_WAKEUP, horario.timeInMillis, pendingIntent)
            }
        } else {
            alarmManager.setAndAllowWhileIdle(AlarmManager.RTC_WAKEUP, horario.timeInMillis, pendingIntent)
        }
    } catch (_: SecurityException) {
        alarmManager.setAndAllowWhileIdle(AlarmManager.RTC_WAKEUP, horario.timeInMillis, pendingIntent)
    }
}

private fun cancelarAlarmeUnico(context: Context, unidadeId: String, tipo: String) {
    val alarmManager = context.getSystemService(Context.ALARM_SERVICE) as? AlarmManager ?: return
    val intent = Intent(context, LeituraEnergiaReceiver::class.java)
    val requestCode = requestCodeNotificacao(unidadeId, tipo)
    val pendingIntent = PendingIntent.getBroadcast(context, requestCode, intent, PendingIntent.FLAG_UPDATE_CURRENT or PendingIntent.FLAG_IMMUTABLE)
    alarmManager.cancel(pendingIntent)
}

fun agendarNotificacoesUnidade(context: Context, unidade: UnidadeResidencial) {
    criarCanaisNotificacao(context)
    val proximoLeitura = calcularProximoHorarioLeituraEnergia(unidade.dataLeituraManual, unidade.vencimentoTexto)
    if (proximoLeitura != null) agendarAlarmeUnico(context, unidade, TIPO_NOTIF_LEITURA, proximoLeitura) else cancelarAlarmeUnico(context, unidade.id, TIPO_NOTIF_LEITURA)
    val proximoVencimento = calcularProximoHorarioVencimentoInquilino(unidade.vencimentoTexto)
    if (proximoVencimento != null) agendarAlarmeUnico(context, unidade, TIPO_NOTIF_VENCIMENTO, proximoVencimento) else cancelarAlarmeUnico(context, unidade.id, TIPO_NOTIF_VENCIMENTO)
}

fun cancelarNotificacoesUnidade(context: Context, unidadeId: String) {
    cancelarAlarmeUnico(context, unidadeId, TIPO_NOTIF_LEITURA)
    cancelarAlarmeUnico(context, unidadeId, TIPO_NOTIF_VENCIMENTO)
    cancelarAlarmeUnico(context, unidadeId, TIPO_NOTIF_LEMBRETE)
}

fun reagendarTodasNotificacoes(context: Context, unidades: List<UnidadeResidencial>) {
    unidades.forEach { agendarNotificacoesUnidade(context, it) }
    agendarProximoLembreteDiario(context)
}

fun obterModeloFaturaPadrao(): String =
    "FATURA FECHADA • [CONDOMINIO]\nImóvel: [IMOVEL]\nFatura referente à: [REFERENCIA]\nChave Pix: [PIX]\nLocatário: [LOCATARIO]\nCPF: [CPF]\nVencimento: [VENCIMENTO]\nLeitura Anterior em kw/h: [LEITURA_ANTERIOR] Kw/h\nLeitura Atual em kw/h: [LEITURA_ATUAL] Kw/h\nAluguel: [ALUGUEL]\nÁgua: [AGUA]\nEnergia ([CONSUMO] x [TARIFA]): [TOTAL_ENERGIA]\nValor Total: [TOTAL]"

fun obterModeloReciboPadrao(): String =
    "Recibo de Pagamento de Aluguel e Demais Despesas\nRecebi de [LOCATARIO], CPF: [CPF], Locatário da \"[IMOVEL]\".\nReferente à: [REFERENCIA]\nAluguel: [ALUGUEL]\nÁgua: [AGUA]\nEnergia ([CONSUMO] x [TARIFA]): [TOTAL_ENERGIA]\nValor Total: [TOTAL]\nData de emissão do recibo: [DATA_EMISSAO]\n[NOME_LOCADOR] - Locador (CPF: [CPF_LOCADOR])"

fun carregarModeloFatura(context: Context): String = obterModeloFaturaPadrao()
fun carregarModeloRecibo(context: Context): String = obterModeloReciboPadrao()

fun obterNomeLocador(context: Context, residencialId: String? = null): String {
    val prefs = context.getSharedPreferences(PREFS_NAME, Context.MODE_PRIVATE)
    val id = residencialId ?: prefs.getString(PREF_RESIDENCIAL_ATIVO, "").orEmpty()
    if (id.isNotBlank()) {
        val nome = carregarDadosLocador(context, id).nomeLocador
        if (nome.isNotBlank()) return nome
    }
    return prefs.getString("nome_locador", "") ?: ""
}

fun obterCpfLocador(context: Context, residencialId: String? = null): String {
    val prefs = context.getSharedPreferences(PREFS_NAME, Context.MODE_PRIVATE)
    val id = residencialId ?: prefs.getString(PREF_RESIDENCIAL_ATIVO, "").orEmpty()
    if (id.isNotBlank()) {
        val cpf = carregarDadosLocador(context, id).cpfLocador
        if (cpf.isNotBlank()) return cpf
    }
    return prefs.getString("cpf_locador", "") ?: ""
}

private fun chaveConfigContratos(residencialId: String): String = "config_contratos_$residencialId"

private fun salvarConfigContratos(context: Context, residencialId: String, pix: String, agua: Double, energia: Double) {
    val json = JSONObject().apply {
        put("chavePix", pix)
        put("valorAgua", agua)
        put("tarifaEnergia", energia)
    }
    context.getSharedPreferences(PREFS_NAME, Context.MODE_PRIVATE)
        .edit().putString(chaveConfigContratos(residencialId), json.toString()).apply()
}

private fun carregarConfigContratos(context: Context, residencialId: String): Triple<String, Double, Double>? {
    val raw = context.getSharedPreferences(PREFS_NAME, Context.MODE_PRIVATE)
        .getString(chaveConfigContratos(residencialId), null) ?: return null
    return try {
        val o = JSONObject(raw)
        Triple(o.optString("chavePix", ""), o.optDouble("valorAgua", 35.0), o.optDouble("tarifaEnergia", 1.21))
    } catch (_: Exception) { null }
}

private fun processarTextoModelo(modelo: String, unidade: UnidadeResidencial, fatura: FaturaFechada?, dataEmissao: String, context: Context): String {
    var texto = modelo
    texto = texto.replace("[CONDOMINIO]", unidade.condominio)
    texto = texto.replace("[IMOVEL]", unidade.imovel)
    texto = texto.replace("[LOCATARIO]", unidade.locatario)
    texto = texto.replace("[CPF]", unidade.cpf)
    texto = texto.replace("[VENCIMENTO]", unidade.vencimentoTexto)
    texto = texto.replace("[NOME_LOCADOR]", obterNomeLocador(context, unidade.residencialId))
    texto = texto.replace("[CPF_LOCADOR]", obterCpfLocador(context, unidade.residencialId))
    texto = texto.replace("[DATA_EMISSAO]", dataEmissao)
    if (fatura != null) {
        texto = texto.replace("[REFERENCIA]", fatura.referencia)
        texto = texto.replace("[PIX]", fatura.chavePixFatura.ifBlank { unidade.chavePix })
        texto = texto.replace("[LEITURA_ANTERIOR]", formatarNumero(fatura.leituraAnterior))
        texto = texto.replace("[LEITURA_ATUAL]", formatarNumero(fatura.leituraAtual))
        texto = texto.replace("[ALUGUEL]", formatarMoeda(fatura.totalAluguel))
        texto = texto.replace("[AGUA]", formatarMoeda(fatura.totalAgua))
        texto = texto.replace("[CONSUMO]", formatarNumero(fatura.consumoEnergia))
        texto = texto.replace("[TARIFA]", formatarMoeda(fatura.tarifaEnergiaUnitaria))
        texto = texto.replace("[TOTAL_ENERGIA]", formatarMoeda(fatura.totalEnergia))
        texto = texto.replace("[TOTAL]", formatarMoeda(fatura.valorTotal))
        if (fatura.energiaFixa) texto = texto.replace("Energia ([CONSUMO] x [TARIFA]):", "Energia:")
    }
    return texto
}

private fun criarDocumentoReciboDaFatura(context: Context, unidade: UnidadeResidencial, fatura: FaturaFechada, dataHoje: String = dataHojeFormatada()): DadosDocumentoGerado {
    val modelo = carregarModeloRecibo(context)
    val texto = processarTextoModelo(modelo, unidade, fatura, dataHoje, context)
    return DadosDocumentoGerado(
        tipo = "RECIBO", titulo = "Recibo - ${unidade.imovel}", texto = texto, referencia = fatura.referencia,
        dataEmissaoRecibo = dataHoje, faturaFechada = true, unidade = unidade,
        leituraAnterior = fatura.leituraAnterior, leituraAtual = fatura.leituraAtual,
        consumoEnergia = fatura.consumoEnergia, valorAluguelUnitario = fatura.valorAluguelUnitario,
        valorAguaUnitario = fatura.valorAguaUnitario, tarifaEnergiaUnitaria = fatura.tarifaEnergiaUnitaria,
        energiaFixa = fatura.energiaFixa, totalAluguel = fatura.totalAluguel, totalAgua = fatura.totalAgua,
        totalEnergia = fatura.totalEnergia, valorTotal = fatura.valorTotal, mostrarQrCode = false, chavePixFatura = fatura.chavePixFatura
    )
}

private fun criarDocumentoReciboCaucao(context: Context, unidade: UnidadeResidencial, valorCaucao: Double, dataPagamentoCaucao: String): DadosDocumentoGerado {
    val dataEmissao = dataPagamentoCaucao.ifBlank { dataHojeFormatada() }
    val nomeLocador = obterNomeLocador(context, unidade.residencialId)
    val cpfLocador = obterCpfLocador(context, unidade.residencialId)
    val valorFormatado = formatarMoeda(valorCaucao)
    val texto = "Recibo de Pagamento de Aluguel Caução\nRecebi de ${unidade.locatario}, CPF: ${unidade.cpf}, Locatário da \"${unidade.imovel}\".\nReferente à: Aluguel Caução\nAluguel Caução: $valorFormatado\nValor Total: $valorFormatado\nData de emissão do recibo: $dataEmissao\n$nomeLocador - Locador (CPF: $cpfLocador)"
    return DadosDocumentoGerado(
        tipo = "RECIBO", titulo = "Recibo Aluguel Caução - ${unidade.imovel}", texto = texto, referencia = "Aluguel Caução",
        dataEmissaoRecibo = dataEmissao, faturaFechada = false, ehReciboCaucao = true, unidade = unidade,
        leituraAnterior = 0.0, leituraAtual = 0.0, consumoEnergia = 0.0, valorAluguelUnitario = valorCaucao,
        valorAguaUnitario = 0.0, tarifaEnergiaUnitaria = 0.0, energiaFixa = true, totalAluguel = valorCaucao,
        totalAgua = 0.0, totalEnergia = 0.0, valorTotal = valorCaucao, mostrarQrCode = false, chavePixFatura = unidade.chavePix
    )
}

private fun mesReferenciaDaData(dataTexto: String, fallback: String = mesAtualFormatado()): String {
    if (dataTexto.isBlank()) return fallback
    val formatos = listOf("dd/MM/yyyy", "dd.MM.yyyy", "dd-MM-yyyy")
    for (fmt in formatos) {
        try {
            val parsed = SimpleDateFormat(fmt, Locale("pt", "BR")).apply { isLenient = false }.parse(dataTexto.trim())
            if (parsed != null) {
                return SimpleDateFormat("MMMM, yyyy", Locale("pt", "BR")).format(parsed).replaceFirstChar { it.uppercase() }
            }
        } catch (_: Exception) {}
    }
    return fallback
}

private fun calcularCaucoesNoMes(unidades: List<UnidadeResidencial>, encerrados: List<ContratoEncerradoRegistro>, mesSelecionado: String): Double {
    val todas = unidades + encerrados.map { it.unidade }
    val mesAlvo = normalizarMesReferencia(mesSelecionado)
    return todas.filter { u ->
        if (u.valorCaucao <= 0.0) return@filter false
        val dataBase = u.dataPagamentoCaucao.ifBlank { u.inicioContrato }
        if (dataBase.isBlank() || dataBase.equals("Não informado", ignoreCase = true)) return@filter false
        normalizarMesReferencia(mesReferenciaDaData(dataBase, "")).equals(mesAlvo, ignoreCase = true)
    }.sumOf { it.valorCaucao }
}

private fun registrarPagamentoCaucaoSeAplicavel(
    historicoAtual: List<RegistroPagamento>,
    unidade: UnidadeResidencial
): List<RegistroPagamento> {
    if (unidade.valorCaucao <= 0.0) return historicoAtual
    val dataRef = unidade.dataPagamentoCaucao.ifBlank {
        unidade.inicioContrato.takeIf { it.isNotBlank() && !it.equals("Não informado", ignoreCase = true) } ?: dataHojeFormatada()
    }
    val mesRef = mesReferenciaDaData(dataRef)
    val existente = historicoAtual.firstOrNull {
        it.unidadeId == unidade.id && it.mesReferencia.equals("Aluguel Caução", ignoreCase = true)
    }
    val registro = RegistroPagamento(
        id = existente?.id ?: UUID.randomUUID().toString(),
        unidadeId = unidade.id,
        imovel = unidade.imovel,
        locatario = unidade.locatario,
        mesReferencia = "Aluguel Caução ($mesRef)",
        valor = unidade.valorCaucao,
        status = "PAGO",
        dataPagamento = dataRef,
        timestamp = existente?.timestamp ?: System.currentTimeMillis()
    )
    return listOf(registro) + historicoAtual.filterNot {
        it.unidadeId == unidade.id && it.mesReferencia.startsWith("Aluguel Caução", ignoreCase = true)
    }
}

@Composable
private fun FundoResidencialDecorativo(
    context: Context,
    residencialId: String = RESIDENCIAL_LARA,
    versaoImagens: Int = 0
) {
    val bmpCustom = remember(residencialId, versaoImagens) {
        carregarBitmapImagemApp(context, "fundo", residencialId)
    }
    val resId = remember { context.resources.getIdentifier("fundo_residencial", "drawable", context.packageName) }
    Box(modifier = Modifier.fillMaxSize().background(MaterialTheme.colorScheme.background)) {
        if (bmpCustom != null) {
            Image(
                bitmap = bmpCustom.asImageBitmap(),
                contentDescription = null,
                contentScale = ContentScale.Crop,
                modifier = Modifier.fillMaxSize().alpha(0.12f)
            )
        } else if (resId != 0) {
            Image(
                painter = painterResource(id = resId),
                contentDescription = null,
                contentScale = ContentScale.Crop,
                modifier = Modifier.fillMaxSize().alpha(0.10f)
            )
        }
    }
}

fun obterDadosLocadorPadrao(residencialId: String): DadosContrato {
    return DadosContrato(
        nomeLocador = "",
        nacionalidadeLocador = "",
        profissaoLocador = "",
        estadoCivilLocador = "",
        rgLocador = "",
        cpfLocador = "",
        enderecoLocador = "",
        enderecoImovel = "",
        nomeResidencial = "",
        cidadeAssinatura = ""
    )
}

fun salvarDadosLocador(context: Context, residencialId: String, dados: DadosContrato) {
    val chave = chaveDadosLocadorDe(residencialId)
    val json = JSONObject().apply {
        put("nomeLocador", dados.nomeLocador)
        put("nacionalidadeLocador", dados.nacionalidadeLocador)
        put("profissaoLocador", dados.profissaoLocador)
        put("estadoCivilLocador", dados.estadoCivilLocador)
        put("rgLocador", dados.rgLocador)
        put("cpfLocador", dados.cpfLocador)
        put("enderecoLocador", dados.enderecoLocador)
        put("enderecoImovel", dados.enderecoImovel)
        put("nomeResidencial", dados.nomeResidencial)
        put("cidadeAssinatura", dados.cidadeAssinatura)
    }
    context.getSharedPreferences(PREFS_NAME, Context.MODE_PRIVATE).edit().putString(chave, json.toString()).apply()
}

fun carregarDadosLocador(context: Context, residencialId: String): DadosContrato {
    val chave = chaveDadosLocadorDe(residencialId)
    val padrao = obterDadosLocadorPadrao(residencialId)
    val raw = context.getSharedPreferences(PREFS_NAME, Context.MODE_PRIVATE).getString(chave, null) ?: return padrao
    return try {
        val o = JSONObject(raw)
        DadosContrato(
            nomeLocador = o.optString("nomeLocador", padrao.nomeLocador).ifBlank { padrao.nomeLocador },
            nacionalidadeLocador = o.optString("nacionalidadeLocador", padrao.nacionalidadeLocador).ifBlank { padrao.nacionalidadeLocador },
            profissaoLocador = o.optString("profissaoLocador", padrao.profissaoLocador).ifBlank { padrao.profissaoLocador },
            estadoCivilLocador = o.optString("estadoCivilLocador", padrao.estadoCivilLocador).ifBlank { padrao.estadoCivilLocador },
            rgLocador = o.optString("rgLocador", padrao.rgLocador).ifBlank { padrao.rgLocador },
            cpfLocador = o.optString("cpfLocador", padrao.cpfLocador).ifBlank { padrao.cpfLocador },
            enderecoLocador = o.optString("enderecoLocador", padrao.enderecoLocador).ifBlank { padrao.enderecoLocador },
            enderecoImovel = o.optString("enderecoImovel", padrao.enderecoImovel).ifBlank { padrao.enderecoImovel },
            nomeResidencial = o.optString("nomeResidencial", padrao.nomeResidencial).ifBlank { padrao.nomeResidencial },
            cidadeAssinatura = o.optString("cidadeAssinatura", padrao.cidadeAssinatura).ifBlank { padrao.cidadeAssinatura }
        )
    } catch (_: Exception) { padrao }
}

fun obterClausulasPadrao(residencialId: String = RESIDENCIAL_LARA): List<String> {
    if (residencialId == RESIDENCIAL_LIMA) {
        return listOf(
            "O prazo da locação é de doze (12) meses, iniciando-se no dia [DATA_INICIO], e findando-se em [DATA_FIM], quando então será considerada finda, independentemente de notificação judicial ou extrajudicial, obrigando-se o(a) LOCATÁRIO(A) a restituir o imóvel, completamente livre e desocupado.",
            "O aluguel convencionado é de [VALOR_ALUGUEL] ([VALOR_ALUGUEL_EXTENSO]) mensais, devendo ser pago, diretamente à [LOCADOR_NOME], estabelecido(a) na [LOCADOR_ENDERECO], ou a quem vier o(a) LOCADOR(A) a indicar, sempre, porém na cidade de Coruripe AL.",
            "O valor do locativo mensal será anualmente reajustado, em acordo entre o LOCADOR(A) e o LOCATÁRIO(A) segundo os índices do IPCA, acumulados no período e, no caso de sua extinção, de forma alternativa, podendo haver negociação direta.",
            "A não observância do prazo estabelecido na cláusula segunda, implicará na incidência de multa diária de 1% sobre o valor do aluguel, até o limite de 10%, acrescido de juros ao mês, ou fração e atualização monetária.",
            "Além do aluguel, é dever do LOCATÁRIO(A) a efetuar o pagamento dos seguintes encargos, que poderão ser exigidos juntamente com o aluguel:\nA. O consumo de energia elétrica;\nB. O consumo de água.",
            "O imóvel objeto deste instrumento é locado exclusivamente para servir de residência ao(à) LOCATÁRIO(A) e sua família, não podendo sua destinação ser alterada, substituída ou acrescida de qualquer outra, sem prévia e expressa anuência do(a) LOCADOR(A).\nFica vedado, outrossim, a sublocação, cessão ou transferência deste contrato, bem como o empréstimo, parcial ou total do imóvel locado, que dependerão também, de prévia e expressa anuência do(a) LOCADOR(A).",
            "O imóvel objeto deste, foi entregue ao(a) LOCATÁRIO(A) nas condições descritas no \"Termo de Vistoria\" devidamente assinado pelas partes, integrando o presente, obrigando-se a devolvê-lo, uma vez finda a locação, nas mesmas condições em que o recebeu, razão pela qual, no momento da restituição das chaves, proceder-se-á a uma nova vistoria.",
            "Deve se o(a) LOCATÁRIO(A) a manter o imóvel sempre limpo e bem cuidado na vigência da locação, correndo por sua conta e risco, não só os pequenos reparos tendentes a sua conservação, mas também as multas a que der causa, por inobservância de quaisquer leis, decretos e/ou regulamentos.",
            "O(A) LOCATÁRIO(A) não poderá fazer no imóvel ou em suas dependências, quaisquer obras ou benfeitorias, sem prévia e expressa anuência do(a) LOCADOR(A), não lhe cabendo direito de retenção, por aquelas que, mesmo necessárias ou consentidas, venham a ser realizadas.",
            "Desde já o (a) LOCATÁRIO(A), deve os regulamentos e as leis vigentes, bem como o direito de vizinhança, evitando a prática de quaisquer atos que possam perturbar a tranquilidade, tais como sons com volumes altos, e fora do horário permitido, destinado às 22:00H",
            "A falta de cumprimento de qualquer cláusula ou condição deste instrumento, incluindo quebra de contrato implicará na sua rescisão, ficando a parte infratora, sujeita ao pagamento de uma multa, equivalente a um mês de aluguel, pelo valor vigente à época da infração, além de perdas e danos."
        )
    }
    return listOf(
        "O objeto de locação é a kitnet '[IMOVEL]' situada no [RESIDENCIAL], localizado na [ENDERECO_IMOVEL].",
        "O prazo da locação é de 12 meses, tendo início na data da assinatura do presente contrato, ocasião em que são entregues as chaves do imóvel ao LOCATÁRIO.",
        "No dia subsequente ao término do prazo estipulado na Cláusula Segunda, o LOCATÁRIO, independentemente de aviso, notificação ou interpelação judicial ou extrajudicial, deverá restituir o imóvel, sob pena, não o fazendo, de pagamento de multa equivalente a [VALOR_ALUGUEL_EXTENSO] ([VALOR_ALUGUEL]) por mês de aluguel, SALVO se, em comum acordo, o presente contrato de locação for prorrogado, ocasião em que deverá ser elaborado obrigatoriamente outro contrato de locação estipulando novo prazo e com reajuste do preço do aluguel, conforme combinação prévia de ambas as partes.",
        "O valor do aluguel mensal será de [VALOR_ALUGUEL_EXTENSO] ([VALOR_ALUGUEL]), que deverá ser pago obrigatoriamente até o dia [DIA_VENCIMENTO] de cada mês, em moeda corrente em mãos ou via PIX do LOCADOR. Assim como água e energia serão pagos diretamente ao LOCADOR, no mesmo vencimento do aluguel. Deverá ser pago o valor de 1 mês de aluguel como caução na data de assinatura deste documento, servindo esse como pagamento do primeiro mês de aluguel.",
        "O atraso no pagamento do aluguel, bem como das despesas ordinárias que incidam sobre o imóvel por mais de 10 dias, será causa de rescisão do contrato de locação, ficando o LOCATÁRIO sujeito a multa equivalente a 1 mês de aluguel.",
        "Serão de responsabilidade do LOCATÁRIO, além do pagamento do aluguel, os pagamentos de água e luz, e todas as demais despesas referentes à conservação do imóvel que digam respeito ao uso do dia a dia.",
        "O LOCATÁRIO está obrigado a devolver o imóvel, nas condições em que recebeu, limpo e conservado, e em pleno funcionamento, ao término do contrato, ainda que rescindido antecipadamente.",
        "O LOCATÁRIO declara estar ciente de que o imóvel ora locado destina-se única e exclusivamente para o seu uso residencial e de sua família, sendo expressamente proibido sublocar, transferir ou ceder o imóvel, bem como manter ou abrigar animais domésticos ou de qualquer espécie na unidade ou nas áreas comuns do Residencial, visando o bem-estar e a higiene coletiva. É igualmente vedado promover festas, algazarras, som alto, gritaria ou quaisquer ruídos e atividades que perturbem o sossego e a tranquilidade dos demais moradores, devendo ser respeitado o silêncio especialmente no período noturno e de descanso, sob pena de advertência e rescisão contratual em caso de reincidência.",
        "O LOCADOR poderá dar como rescindido o presente contrato de locação de pleno direito, independentemente de qualquer interpelação judicial, sem que assista ao LOCATÁRIO direito a qualquer indenização ou reclamação, quando ao seu critério, ocorrer o descumprimento de qualquer cláusula do presente contrato.",
        "É vedado ao LOCATÁRIO a colocação de placas, bandeiras, cartazes, painéis, luminosos, antenas, ou quaisquer outras, nas paredes externas do imóvel, sem a prévia e expressa autorização do LOCADOR, respondendo pelos danos que forem causados ao imóvel ainda que eventualmente autorizado.",
        "Deve o LOCATÁRIO levar imediatamente ao conhecimento do LOCADOR o surgimento de qualquer dano ou defeito cuja reparação a este incumba, sob pena de ser responsabilizado pelos prejuízos decorrentes da inércia.",
        "Deve o LOCATÁRIO realizar a imediata reparação dos danos causados no imóvel provocados por si, seus dependentes, familiares ou visitantes, vedada a retenção do aluguel.",
        "É facultado ao LOCADOR vistoriar, sempre que achar conveniente, para a certeza do cumprimento das obrigações assumidas neste contrato. Tendo aviso de antemão e ambas as partes estando cientes.",
        "É de total ciência do LOCATÁRIO que o imóvel ainda está em obras, e que poderá haver barulho de máquinas e pessoas trabalhando durante o dia, noite ou fins de semana. Além de concordar que as partes inacabadas da obra serão concluídas conforme disponibilidade do LOCADOR. Não podendo o LOCATÁRIO reter o pagamento do aluguel em virtude das obras."
    )
}

fun obterParagrafosPadrao(residencialId: String = RESIDENCIAL_LARA): List<Pair<Int, String>> {
    if (residencialId == RESIDENCIAL_LIMA) {
        return listOf(
            11 to "E por estarem assim justas e contratadas, assinam o presente, em duas (02) vias, de igual teor e forma, na presença das testemunhas retro, para que surta seus legais e jurídicos efeitos, obrigando-se ambas as partes, ao fiel cumprimento de todas as suas cláusulas e condições."
        )
    }
    return listOf(
        2 to "Se o LOCATÁRIO desocupar o imóvel antes do prazo estipulado na Cláusula Segunda, ficará obrigado a pagar, a título de multa, o valor equivalente a [VALOR_ALUGUEL_EXTENSO] ([VALOR_ALUGUEL]) de aluguel, valor que será utilizado para reparos e preparação para realugar o imóvel.",
        4 to "Em caso de atraso no pagamento do aluguel no prazo estipulado na Cláusula Quarta, será aplicada automaticamente multa de 2% (dois por cento), [VALOR_MULTA_EXTENSO] ([VALOR_MULTA]) sobre o valor do aluguel a cada dia de atraso.",
        4 to "O LOCATÁRIO não poderá reter o pagamento do aluguel mensal ou outros encargos, sob a alegação de não atendimento de suas eventuais exigências.",
        6 to "A taxa de água fixa é de [VALOR_AGUA_EXTENSO] ([VALOR_AGUA]), podendo ser reajustada caso o órgão responsável pelo abastecimento (DAESC) o faça. A taxa de energia elétrica é cobrada individualmente de acordo com o consumo do locatário. Podendo o mesmo conferir seu consumo no medidor localizado na própria unidade alvo deste contrato, sendo cobrado com base no preço cedido pela concessionária de energia elétrica (Equatorial). Somam-se Consumo + valor proporcional de iluminação pública, conforme previsto em lei."
    )
}

fun salvarClausulasEditadas(context: Context, residencialId: String, clausulas: List<String>, paragrafos: List<Pair<Int, String>>) {
    val chave = chaveClausulasDe(residencialId)
    val arrClausulas = JSONArray(); clausulas.forEach { arrClausulas.put(it) }
    val arrParagrafos = JSONArray(); paragrafos.forEach { p ->
        arrParagrafos.put(JSONObject().apply { put("clausula", p.first); put("texto", p.second) })
    }
    val json = JSONObject().apply { put("clausulas", arrClausulas); put("paragrafos", arrParagrafos) }
    context.getSharedPreferences(PREFS_NAME, Context.MODE_PRIVATE).edit().putString(chave, json.toString()).apply()
}

fun carregarClausulasEditadas(context: Context, residencialId: String): Pair<List<String>, List<Pair<Int, String>>> {
    val chave = chaveClausulasDe(residencialId)
    val raw = context.getSharedPreferences(PREFS_NAME, Context.MODE_PRIVATE).getString(chave, null)
        ?: return Pair(obterClausulasPadrao(residencialId), obterParagrafosPadrao(residencialId))
    return try {
        val json = JSONObject(raw)
        val arrC = json.optJSONArray("clausulas") ?: JSONArray()
        val arrP = json.optJSONArray("paragrafos") ?: JSONArray()
        val clausulas = if (arrC.length() == 0) obterClausulasPadrao(residencialId) else (0 until arrC.length()).map { arrC.getString(it) }
        val paragrafos = if (arrP.length() == 0) obterParagrafosPadrao(residencialId) else (0 until arrP.length()).map {
            val o = arrP.getJSONObject(it); Pair(o.optInt("clausula"), o.optString("texto"))
        }
        Pair(clausulas, paragrafos)
    } catch (_: Exception) { Pair(obterClausulasPadrao(residencialId), obterParagrafosPadrao(residencialId)) }
}

fun numeroPorExtenso(valor: Double): String {
    val valorArredondado = Math.round(valor * 100) / 100.0
    val inteiro = valorArredondado.toLong()
    val centavos = ((valorArredondado - inteiro) * 100).toInt().coerceIn(0, 99)

    val partes = mutableListOf<String>()
    if (inteiro > 0) {
        val extensoInteiro = inteiroPorExtenso(inteiro)
        if (extensoInteiro == "um") {
            partes.add("um real")
        } else {
            partes.add("$extensoInteiro reais")
        }
    }
    if (centavos > 0) {
        val extensoCentavos = inteiroPorExtenso(centavos.toLong())
        if (partes.isEmpty()) {
            if (centavos == 1) partes.add("um centavo")
            else partes.add("$extensoCentavos centavos")
        } else {
            if (centavos == 1) partes.add("e um centavo")
            else partes.add("e $extensoCentavos centavos")
        }
    }
    if (partes.isEmpty()) return "zero reais"
    return partes.joinToString(" ")
}

private fun inteiroPorExtenso(n: Long): String {
    if (n == 0L) return "zero"
    if (n == 100L) return "cem"

    val bilhoes = n / 1_000_000_000
    val milhoes = (n % 1_000_000_000) / 1_000_000
    val milhares = (n % 1_000_000) / 1_000
    val resto = n % 1_000

    val partes = mutableListOf<String>()
    if (bilhoes > 0) {
        partes.add(inteiroPorExtensoMenor(bilhoes))
        partes.add(if (bilhoes == 1L) "bilhão" else "bilhões")
    }
    if (milhoes > 0) {
        partes.add(inteiroPorExtensoMenor(milhoes))
        partes.add(if (milhoes == 1L) "milhão" else "milhões")
    }
    if (milhares > 0) {
        partes.add(inteiroPorExtensoMenor(milhares))
        partes.add("mil")
    }
    if (resto > 0) {
        if (partes.isNotEmpty() && milhares == 0L) {
            partes.add("e")
        }
        partes.add(inteiroPorExtensoMenor(resto))
    }
    return partes.joinToString(" ")
}

private fun inteiroPorExtensoMenor(n: Long): String {
    val unidades = arrayOf("", "um", "dois", "três", "quatro", "cinco", "seis", "sete", "oito", "nove")
    val dezADezenove = arrayOf("dez", "onze", "doze", "treze", "quatorze", "quinze", "dezesseis", "dezessete", "dezoito", "dezenove")
    val dezenas = arrayOf("", "", "vinte", "trinta", "quarenta", "cinquenta", "sessenta", "setenta", "oitenta", "noventa")
    val centenas = arrayOf("", "cento", "duzentos", "trezentos", "quatrocentos", "quinhentos", "seiscentos", "setecentos", "oitocentos", "novecentos")

    val c = (n / 100).toInt()
    val d = ((n % 100) / 10).toInt()
    val u = (n % 10).toInt()
    val partes = mutableListOf<String>()

    if (c > 0) partes.add(centenas[c])
    if (d == 1) {
        partes.add(dezADezenove[u])
    } else {
        if (d > 0) partes.add(dezenas[d])
        if (u > 0) {
            if (d > 0) partes.add("e")
            partes.add(unidades[u])
        }
    }
    return partes.joinToString(" ")
}

fun ordinalPorExtenso(n: Int): String = when (n) {
    1 -> "1ª"; 2 -> "2ª"; 3 -> "3ª"; 4 -> "4ª"; 5 -> "5ª"; 6 -> "6ª"; 7 -> "7ª"; 8 -> "8ª"; 9 -> "9ª"; 10 -> "10ª"
    11 -> "11ª"; 12 -> "12ª"; 13 -> "13ª"; 14 -> "14ª"; 15 -> "15ª"; 16 -> "16ª"; 17 -> "17ª"; 18 -> "18ª"; 19 -> "19ª"; 20 -> "20ª"
    else -> "${n}ª"
}

fun clausulaExtensoFeminino(n: Int): String = when (n) {
    1 -> "PRIMEIRA"
    2 -> "SEGUNDA"
    3 -> "TERCEIRA"
    4 -> "QUARTA"
    5 -> "QUINTA"
    6 -> "SEXTA"
    7 -> "SÉTIMA"
    8 -> "OITAVA"
    9 -> "NONA"
    10 -> "DÉCIMA"
    11 -> "DÉCIMA-PRIMEIRA"
    12 -> "DÉCIMA-SEGUNDA"
    else -> "${n}ª"
}

private fun converterDataPorExtenso(data: String): String {
    val partes = data.split("/")
    if (partes.size != 3) return data
    val dia = partes[0].toIntOrNull() ?: return data
    val mes = partes[1].toIntOrNull() ?: return data
    val ano = partes[2].toIntOrNull() ?: return data
    val meses = arrayOf("janeiro", "fevereiro", "março", "abril", "maio", "junho", "julho", "agosto", "setembro", "outubro", "novembro", "dezembro")
    val mesIndex = (mes - 1).coerceIn(0, 11)
    return "$dia de ${meses[mesIndex]} de $ano"
}

fun gerarContratoPdf(
    context: Context,
    unidade: UnidadeResidencial,
    dados: DadosContrato,
    clausulas: List<String>,
    paragrafos: List<Pair<Int, String>>
): File? {
    return try {
        val pasta = File(context.filesDir, "documentos_pdf").apply { mkdirs() }
        val nomeImovel = unidade.imovel.replace(Regex("[^a-zA-Z0-9_-]"), "_")
        val arq = File(pasta, "Contrato_${nomeImovel}_${System.currentTimeMillis()}.pdf")

        val ehLima = unidade.residencialId == RESIDENCIAL_LIMA
        val valorAluguel = formatarMoeda(unidade.valorAluguel)
        val valorAluguelExtenso = numeroPorExtenso(unidade.valorAluguel)
        val valorAluguelExtensoCap = valorAluguelExtenso.replaceFirstChar { it.uppercase() }
        val valorMulta = formatarMoeda(unidade.valorAluguel * 0.02)
        val valorMultaExtenso = numeroPorExtenso(unidade.valorAluguel * 0.02).replaceFirstChar { it.uppercase() }
        val valorAgua = formatarMoeda(unidade.valorAgua)
        val valorAguaExtenso = numeroPorExtenso(unidade.valorAgua).replaceFirstChar { it.uppercase() }
        val diaVenc = extrairDiaVencimento(unidade.vencimentoTexto)
        val dataFimTexto = unidade.vencimentoContrato.takeIf { it.isNotBlank() && !it.equals("Não informado", ignoreCase = true) } ?: "27/09/2027"

        fun substituir(texto: String): String {
            var t = texto
            t = t.replace("[IMOVEL]", unidade.imovel)
            t = t.replace("[RESIDENCIAL]", dados.nomeResidencial.ifBlank { unidade.condominio })
            t = t.replace("[ENDERECO_IMOVEL]", dados.enderecoImovel)
            t = t.replace("[LOCADOR_NOME]", dados.nomeLocador)
            t = t.replace("[LOCADOR_ENDERECO]", dados.enderecoLocador)
            t = t.replace("[DATA_INICIO]", unidade.inicioContrato)
            t = t.replace("[DATA_FIM]", dataFimTexto)
            t = t.replace("[VALOR_ALUGUEL_EXTENSO]", if (ehLima) valorAluguelExtenso else valorAluguelExtensoCap)
            t = t.replace("[VALOR_ALUGUEL]", valorAluguel)
            t = t.replace("[VALOR_MULTA_EXTENSO]", valorMultaExtenso)
            t = t.replace("[VALOR_MULTA]", valorMulta)
            t = t.replace("[VALOR_AGUA_EXTENSO]", valorAguaExtenso)
            t = t.replace("[VALOR_AGUA]", valorAgua)
            t = t.replace("[DIA_VENCIMENTO]", diaVenc.toString())
            return t
        }

        val pdf = PdfDocument()
        val largura = 595f; val altura = 842f
        val margem = 40f
        val areaUtil = largura - margem * 2
        val topo = 36f; val rodape = altura - 40f

        val pTitulo = Paint().apply { color = Color.parseColor("#1B3B2B"); textSize = 13f; isFakeBoldText = true; isAntiAlias = true; textAlign = Paint.Align.CENTER }
        val pSecao = Paint().apply { color = Color.parseColor("#2B3A32"); textSize = 9f; isFakeBoldText = true; isAntiAlias = true }
        val pTexto = Paint().apply { color = Color.parseColor("#1A1A1A"); textSize = 8.5f; isAntiAlias = true }
        val pLinha = Paint().apply { color = Color.parseColor("#4A8562"); strokeWidth = 1.2f; isAntiAlias = true }

        fun quebrarTexto(texto: String, paint: Paint, maxLargura: Float): List<String> {
            val linhas = mutableListOf<String>()
            for (blocoQuebra in texto.split("\n")) {
                val palavras = blocoQuebra.split(" ")
                var atual = ""
                for (p in palavras) {
                    val teste = if (atual.isEmpty()) p else "$atual $p"
                    if (paint.measureText(teste) <= maxLargura) atual = teste
                    else { if (atual.isNotEmpty()) linhas.add(atual); atual = p }
                }
                if (atual.isNotEmpty()) linhas.add(atual)
            }
            return linhas
        }

        var paginaAtual = 1
        var page = pdf.startPage(PdfDocument.PageInfo.Builder(largura.toInt(), altura.toInt(), paginaAtual).create())
        var canvas = page.canvas
        var y = topo

        val bmpLogo = carregarBitmapDrawable(context, "logo_residencial", unidade.residencialId)
        val alturaLogo = 70f
        if (bmpLogo != null && bmpLogo.width > 0) {
            val rectLogo = RectF(margem, y, largura - margem, y + alturaLogo)
            val cor = bmpLogo.getPixel(bmpLogo.width / 2, 1)
            val pBg = Paint().apply { color = cor; style = Paint.Style.FILL; isAntiAlias = true }
            canvas.drawRoundRect(rectLogo, 4f, 4f, pBg)
            val esc = minOf(areaUtil / bmpLogo.width, alturaLogo / bmpLogo.height)
            val w = bmpLogo.width * esc; val h = bmpLogo.height * esc
            val l = margem + (areaUtil - w) / 2f; val t = y + (alturaLogo - h) / 2f
            canvas.drawBitmap(bmpLogo, null, RectF(l, t, l + w, t + h), Paint(Paint.FILTER_BITMAP_FLAG or Paint.ANTI_ALIAS_FLAG))
        }
        y += alturaLogo + 14f

        canvas.drawText(if (ehLima) "CONTRATO DE LOCAÇÃO RESIDENCIAL" else "CONTRATO DE LOCAÇÃO DE IMÓVEL RESIDENCIAL", largura / 2f, y, pTitulo)
        y += 14f
        canvas.drawLine(margem, y, largura - margem, y, pLinha)
        y += 14f

        fun desenharBloco(texto: String, paint: Paint, indent: Float = 0f, espacoEntre: Float = 11f): Float {
            val linhas = quebrarTexto(texto, paint, areaUtil - indent)
            for (linha in linhas) {
                if (y > rodape - 20f) {
                    pdf.finishPage(page)
                    paginaAtual++
                    page = pdf.startPage(PdfDocument.PageInfo.Builder(largura.toInt(), altura.toInt(), paginaAtual).create())
                    canvas = page.canvas
                    y = topo
                }
                canvas.drawText(linha, margem + indent, y, paint)
                y += espacoEntre
            }
            return y
        }

        if (ehLima) {
            val locadorTexto = "LOCADOR: ${dados.nomeLocador}, nacionalidade ${dados.nacionalidadeLocador}, estado civil ${dados.estadoCivilLocador}, profissão ${dados.profissaoLocador}, portador da carteira de identidade RG ${dados.rgLocador} e inscrito no CPF sob o n° ${dados.cpfLocador}, residente e domiciliado à ${dados.enderecoLocador}."
            desenharBloco(locadorTexto, pTexto)
            y += 4f

            val estadoCivilLoc = if (dados.naoInformarEstadoCivil) "" else "estado civil ${dados.estadoCivilLocatario}, "
            val rgLoc = if (!dados.naoInformarRg && dados.rgLocatario.isNotBlank()) "RG ${dados.rgLocatario}, " else ""
            val nascLoc = if (dados.dataNascimentoLocatario.isNotBlank()) "nascido em ${converterDataPorExtenso(dados.dataNascimentoLocatario)}, " else ""
            val locatarioTexto = "LOCATÁRIO: ${unidade.locatario}, nacionalidade brasileira, ${estadoCivilLoc}${nascLoc}${rgLoc}inscrito no CPF sob o n° ${unidade.cpf}."
            desenharBloco(locatarioTexto, pTexto)
            y += 6f

            if (dados.enderecoImovel.isNotBlank()) {
                desenharBloco("OBJETO: ${dados.enderecoImovel}.", pTexto)
                y += 6f
            }
        } else {
            val locadorTexto = "LOCADOR: ${dados.nomeLocador}, ${dados.estadoCivilLocador}, RG nº ${dados.rgLocador} e CPF ${dados.cpfLocador}, residente e domiciliado na ${dados.enderecoLocador}."
            desenharBloco(locadorTexto, pTexto)
            y += 4f

            val estadoCivilLoc = if (dados.naoInformarEstadoCivil) "" else "${dados.estadoCivilLocatario}, "
            val rgLoc = if (!dados.naoInformarRg && dados.rgLocatario.isNotBlank()) "RG ${dados.rgLocatario} e " else ""
            val locatarioTexto = "LOCATÁRIO: ${unidade.locatario}, ${estadoCivilLoc}${rgLoc}CPF ${unidade.cpf}, residente e domiciliado no endereço do imóvel objeto do presente contrato."
            desenharBloco(locatarioTexto, pTexto)
            y += 6f

            val introTexto = "As partes acima mencionadas, pelo presente contrato particular, ajustam a locação de um imóvel residencial, de acordo com as cláusulas que seguem:"
            desenharBloco(introTexto, pTexto)
            y += 8f
        }

        for ((idx, clausula) in clausulas.withIndex()) {
            val numClausula = idx + 1
            val rotulo = if (ehLima) "CLÁUSULA ${clausulaExtensoFeminino(numClausula)}" else "CLÁUSULA ${ordinalPorExtenso(numClausula)}"
            val textoClausula = "$rotulo: ${substituir(clausula)}"
            desenharBloco(textoClausula, pTexto)
            y += 3f

            val paras = paragrafos.filter { it.first == numClausula }
            for ((i, p) in paras.withIndex()) {
                val numPar = when (i) { 0 -> "PRIMEIRO"; 1 -> "SEGUNDO"; 2 -> "TERCEIRO"; 3 -> "QUARTO"; else -> "${i + 1}º" }
                val textoPar = if (ehLima) substituir(p.second) else "PARÁGRAFO $numPar: ${substituir(p.second)}"
                desenharBloco(textoPar, pTexto, indent = if (ehLima) 0f else 10f)
                y += 2f
            }
            y += 5f
        }

        y += 10f
        if (y > rodape - 120f) {
            pdf.finishPage(page)
            paginaAtual++
            page = pdf.startPage(PdfDocument.PageInfo.Builder(largura.toInt(), altura.toInt(), paginaAtual).create())
            canvas = page.canvas
            y = topo
        }
        val dataAssin = dados.dataAssinatura.ifBlank { dataHojeFormatada() }
        val dataPorExtenso = converterDataPorExtenso(dataAssin)
        canvas.drawText("${dados.cidadeAssinatura}, $dataPorExtenso.", margem, y, pTexto)
        y += 40f

        if (ehLima) {
            val linhasAssinatura = listOf(
                "LOCADOR(A): ${dados.nomeLocador}",
                "LOCATÁRIO(A): ${unidade.locatario}",
                "TESTEMUNHA 1: _______________________________",
                "TESTEMUNHA 2: _______________________________"
            )
            for (linhaAss in linhasAssinatura) {
                if (y > rodape - 20f) {
                    pdf.finishPage(page)
                    paginaAtual++
                    page = pdf.startPage(PdfDocument.PageInfo.Builder(largura.toInt(), altura.toInt(), paginaAtual).create())
                    canvas = page.canvas
                    y = topo
                }
                canvas.drawLine(margem + 20f, y, largura - margem - 20f, y, pLinha)
                y += 12f
                canvas.drawText(linhaAss, margem + 20f, y, pSecao)
                y += 22f
            }
        } else {
            val meio = largura / 2f
            canvas.drawLine(margem + 20f, y, meio - 20f, y, pLinha)
            canvas.drawLine(meio + 20f, y, largura - margem - 20f, y, pLinha)
            y += 12f
            val textoLocador = "LOCADOR"; val textoLocatario = "LOCATÁRIO"
            canvas.drawText(textoLocador, margem + 20f + ((meio - 20f - margem - 20f) - pTexto.measureText(textoLocador)) / 2f, y, pSecao)
            canvas.drawText(textoLocatario, meio + 20f + ((largura - margem - 20f - meio - 20f) - pTexto.measureText(textoLocatario)) / 2f, y, pSecao)
            y += 12f
            canvas.drawText(dados.nomeLocador, margem + 20f + ((meio - 20f - margem - 20f) - pTexto.measureText(dados.nomeLocador)) / 2f, y, pTexto)
            canvas.drawText(unidade.locatario, meio + 20f + ((largura - margem - 20f - meio - 20f) - pTexto.measureText(unidade.locatario)) / 2f, y, pTexto)
            y += 10f
            val textoCpfLocador = "CPF: ${dados.cpfLocador}"; val textoCpfLocatario = "CPF: ${unidade.cpf}"
            canvas.drawText(textoCpfLocador, margem + 20f + ((meio - 20f - margem - 20f) - pTexto.measureText(textoCpfLocador)) / 2f, y, pTexto)
            canvas.drawText(textoCpfLocatario, meio + 20f + ((largura - margem - 20f - meio - 20f) - pTexto.measureText(textoCpfLocatario)) / 2f, y, pTexto)
        }

        pdf.finishPage(page)
        FileOutputStream(arq).use { pdf.writeTo(it) }
        pdf.close()
        arq
    } catch (e: Exception) {
        e.printStackTrace()
        null
    }
}

@Composable
fun DialogSelecionarUnidadeContrato(
    unidades: List<UnidadeResidencial>,
    onSelecionar: (UnidadeResidencial) -> Unit,
    onDismiss: () -> Unit
) {
    AlertDialog(
        onDismissRequest = onDismiss,
        title = { Text("📝 Criar Documento de Contrato", fontWeight = FontWeight.Bold) },
        text = {
            Column(verticalArrangement = Arrangement.spacedBy(8.dp)) {
                Text("Selecione a unidade para gerar o contrato:", style = MaterialTheme.typography.bodyMedium)
                if (unidades.isEmpty()) {
                    Text("Nenhuma unidade ativa cadastrada.", style = MaterialTheme.typography.bodySmall)
                } else {
                    LazyColumn(Modifier.fillMaxWidth().heightIn(max = 360.dp), verticalArrangement = Arrangement.spacedBy(6.dp)) {
                        items(unidades) { u ->
                            OutlinedCard(
                                modifier = Modifier.fillMaxWidth().clickable { onSelecionar(u) }
                            ) {
                                Row(
                                    Modifier.fillMaxWidth().padding(12.dp),
                                    horizontalArrangement = Arrangement.SpaceBetween,
                                    verticalAlignment = Alignment.CenterVertically
                                ) {
                                    Column(Modifier.weight(1f)) {
                                        Text(u.imovel, fontWeight = FontWeight.Bold)
                                        Text(u.locatario, style = MaterialTheme.typography.bodySmall)
                                    }
                                    Text("→", style = MaterialTheme.typography.titleMedium)
                                }
                            }
                        }
                    }
                }
            }
        },
        confirmButton = { TextButton(onClick = onDismiss) { Text("Cancelar") } }
    )
}

@Composable
fun DialogCriarContrato(
    unidade: UnidadeResidencial,
    residencialId: String,
    onGerarContrato: (UnidadeResidencial, DadosContrato, List<String>, List<Pair<Int, String>>) -> Unit,
    onDismiss: () -> Unit
) {
    val context = LocalContext.current
    val ehLima = residencialId == RESIDENCIAL_LIMA
    val dadosSalvos = remember(residencialId) { carregarDadosLocador(context, residencialId) }
    val (clausulasPadrao, paragrafosPadrao) = remember(residencialId) { carregarClausulasEditadas(context, residencialId) }

    var clausulas by remember(residencialId) { mutableStateOf(clausulasPadrao.toMutableList()) }
    var paragrafos by remember(residencialId) { mutableStateOf(paragrafosPadrao.toMutableList()) }

    var locatario by remember { mutableStateOf(unidade.locatario) }
    var cpfLocatario by remember { mutableStateOf(unidade.cpf) }
    var rgLocatario by remember { mutableStateOf("") }
    var naoInformarRg by remember { mutableStateOf(false) }
    var dataNascimentoLocatario by remember { mutableStateOf("") }
    var estadoCivilLocatario by remember { mutableStateOf(if (ehLima) "casado" else "Solteiro(a)") }
    var naoInformarEstadoCivil by remember { mutableStateOf(false) }
    var imovel by remember { mutableStateOf(unidade.imovel) }
    var valorAluguel by remember { mutableStateOf(formatarNumeroSemVirgulaPonto(unidade.valorAluguel)) }
    var diaVencimento by remember { mutableStateOf(unidade.vencimentoTexto) }
    var dataInicio by remember { mutableStateOf(unidade.inicioContrato) }
    var dataFim by remember { mutableStateOf(unidade.vencimentoContrato) }

    var nomeLocador by remember { mutableStateOf(dadosSalvos.nomeLocador) }
    var nacionalidadeLocador by remember { mutableStateOf(dadosSalvos.nacionalidadeLocador) }
    var profissaoLocador by remember { mutableStateOf(dadosSalvos.profissaoLocador) }
    var estadoCivilLocador by remember { mutableStateOf(dadosSalvos.estadoCivilLocador) }
    var rgLocador by remember { mutableStateOf(dadosSalvos.rgLocador) }
    var cpfLocador by remember { mutableStateOf(dadosSalvos.cpfLocador) }
    var enderecoLocador by remember { mutableStateOf(dadosSalvos.enderecoLocador) }

    var enderecoImovel by remember { mutableStateOf(dadosSalvos.enderecoImovel) }
    var nomeResidencial by remember { mutableStateOf(dadosSalvos.nomeResidencial) }
    var dataAssinatura by remember { mutableStateOf(dataHojeFormatada()) }
    var cidadeAssinatura by remember { mutableStateOf(dadosSalvos.cidadeAssinatura) }

    var mostrarEditorClausulas by remember { mutableStateOf(false) }
    var mostrarDropdownEstadoCivil by remember { mutableStateOf(false) }

    if (mostrarEditorClausulas) {
        DialogEditarClausulas(
            clausulas = clausulas,
            paragrafos = paragrafos,
            residencialId = residencialId,
            onSalvar = { novasClausulas, novosParagrafos ->
                clausulas = novasClausulas.toMutableList()
                paragrafos = novosParagrafos.toMutableList()
                mostrarEditorClausulas = false
            },
            onDismiss = { mostrarEditorClausulas = false }
        )
        return
    }

    val opcoesEstadoCivil = listOf("Solteiro(a)", "Casado(a)", "casado", "Divorciado(a)", "Viúvo(a)", "União Estável")

    AlertDialog(
        onDismissRequest = onDismiss,
        title = { Text("📝 Dados do Contrato", fontWeight = FontWeight.Bold) },
        text = {
            Column(
                Modifier.fillMaxWidth().heightIn(max = 520.dp).verticalScroll(rememberScrollState()),
                verticalArrangement = Arrangement.spacedBy(8.dp)
            ) {
                Text("LOCATÁRIO", fontWeight = FontWeight.Bold, color = MaterialTheme.colorScheme.primary)
                OutlinedTextField(locatario, { locatario = it }, label = { Text("Nome do Locatário") }, singleLine = true)
                OutlinedTextField(cpfLocatario, { cpfLocatario = it }, label = { Text("CPF") }, singleLine = true)
                if (!naoInformarRg) {
                    OutlinedTextField(rgLocatario, { rgLocatario = it }, label = { Text("RG") }, singleLine = true)
                }
                Row(verticalAlignment = Alignment.CenterVertically) {
                    Checkbox(naoInformarRg, {
                        naoInformarRg = it
                        if (it) rgLocatario = ""
                    })
                    Text("Não informar RG", style = MaterialTheme.typography.bodySmall)
                }
                if (ehLima) {
                    OutlinedTextField(dataNascimentoLocatario, { dataNascimentoLocatario = it }, label = { Text("Data de Nascimento (DD/MM/AAAA)") }, singleLine = true)
                }

                Row(verticalAlignment = Alignment.CenterVertically) {
                    Checkbox(naoInformarEstadoCivil, { naoInformarEstadoCivil = it })
                    Text("Não informar estado civil", style = MaterialTheme.typography.bodySmall)
                }
                if (!naoInformarEstadoCivil) {
                    Box {
                        OutlinedTextField(
                            value = estadoCivilLocatario,
                            onValueChange = {},
                            label = { Text("Estado Civil") },
                            singleLine = true,
                            readOnly = true,
                            modifier = Modifier.fillMaxWidth()
                        )
                        Box(Modifier.matchParentSize().clickable { mostrarDropdownEstadoCivil = true })
                        DropdownMenu(mostrarDropdownEstadoCivil, { mostrarDropdownEstadoCivil = false }) {
                            opcoesEstadoCivil.forEach { op ->
                                DropdownMenuItem(text = { Text(op) }, onClick = { estadoCivilLocatario = op; mostrarDropdownEstadoCivil = false })
                            }
                        }
                    }
                }
                OutlinedTextField(imovel, { imovel = it }, label = { Text("Kitnet / Unidade") }, singleLine = true)
                OutlinedTextField(valorAluguel, { valorAluguel = it }, label = { Text("Valor Aluguel (R$)") }, keyboardOptions = KeyboardOptions(keyboardType = KeyboardType.Decimal), singleLine = true)
                OutlinedTextField(diaVencimento, { diaVencimento = it }, label = { Text("Vencimento (ex: Dia 10)") }, singleLine = true)
                OutlinedTextField(dataInicio, { dataInicio = it }, label = { Text("Início do Contrato (DD/MM/AAAA)") }, singleLine = true)
                if (ehLima) {
                    OutlinedTextField(dataFim, { dataFim = it }, label = { Text("Fim do Contrato (DD/MM/AAAA)") }, singleLine = true)
                }

                HorizontalDivider(Modifier.padding(vertical = 6.dp))
                Text("LOCADOR", fontWeight = FontWeight.Bold, color = MaterialTheme.colorScheme.primary)
                OutlinedTextField(nomeLocador, { nomeLocador = it }, label = { Text("Nome") }, singleLine = true)
                if (ehLima) {
                    OutlinedTextField(nacionalidadeLocador, { nacionalidadeLocador = it }, label = { Text("Nacionalidade") }, singleLine = true)
                    OutlinedTextField(profissaoLocador, { profissaoLocador = it }, label = { Text("Profissão") }, singleLine = true)
                }
                OutlinedTextField(estadoCivilLocador, { estadoCivilLocador = it }, label = { Text("Estado Civil") }, singleLine = true)
                OutlinedTextField(rgLocador, { rgLocador = it }, label = { Text("RG") }, singleLine = true)
                OutlinedTextField(cpfLocador, { cpfLocador = it }, label = { Text("CPF") }, singleLine = true)
                OutlinedTextField(enderecoLocador, { enderecoLocador = it }, label = { Text("Endereço do Locador") }, singleLine = true)

                HorizontalDivider(Modifier.padding(vertical = 6.dp))
                Text("IMÓVEL / RESIDENCIAL", fontWeight = FontWeight.Bold, color = MaterialTheme.colorScheme.primary)
                OutlinedTextField(nomeResidencial, { nomeResidencial = it }, label = { Text("Nome do Residencial") }, singleLine = true)
                OutlinedTextField(enderecoImovel, { enderecoImovel = it }, label = { Text("Endereço do Imóvel") }, singleLine = true)
                OutlinedTextField(dataAssinatura, { dataAssinatura = it }, label = { Text("Data da Assinatura (DD/MM/AAAA)") }, singleLine = true)
                OutlinedTextField(cidadeAssinatura, { cidadeAssinatura = it }, label = { Text("Cidade da Assinatura") }, singleLine = true)

                HorizontalDivider(Modifier.padding(vertical = 6.dp))
                OutlinedButton(
                    onClick = { mostrarEditorClausulas = true },
                    modifier = Modifier.fillMaxWidth()
                ) { Text("✏️ Editar Cláusulas (${clausulas.size} cláusulas)") }

                Text(
                    "O contrato será gerado em PDF e salvo apenas no Histórico.",
                    style = MaterialTheme.typography.labelSmall,
                    color = MaterialTheme.colorScheme.secondary
                )
            }
        },
        confirmButton = {
            Button({
                val dados = DadosContrato(
                    rgLocatario = if (naoInformarRg) "" else rgLocatario.trim(),
                    naoInformarRg = naoInformarRg,
                    dataNascimentoLocatario = dataNascimentoLocatario,
                    estadoCivilLocatario = estadoCivilLocatario,
                    naoInformarEstadoCivil = naoInformarEstadoCivil,
                    nomeLocador = nomeLocador,
                    nacionalidadeLocador = nacionalidadeLocador,
                    profissaoLocador = profissaoLocador,
                    estadoCivilLocador = estadoCivilLocador,
                    rgLocador = rgLocador,
                    cpfLocador = cpfLocador,
                    enderecoLocador = enderecoLocador,
                    enderecoImovel = enderecoImovel,
                    nomeResidencial = nomeResidencial,
                    dataAssinatura = dataAssinatura,
                    cidadeAssinatura = cidadeAssinatura
                )

                salvarDadosLocador(context, residencialId, dados)
                salvarClausulasEditadas(context, residencialId, clausulas.toList(), paragrafos.toList())

                val unidadeTemporaria = unidade.copy(
                    locatario = locatario,
                    cpf = cpfLocatario,
                    imovel = imovel,
                    valorAluguel = valorAluguel.replace(",", ".").toDoubleOrNull() ?: unidade.valorAluguel,
                    vencimentoTexto = diaVencimento,
                    inicioContrato = dataInicio,
                    vencimentoContrato = if (ehLima && dataFim.isNotBlank()) dataFim else unidade.vencimentoContrato
                )
                onGerarContrato(unidadeTemporaria, dados, clausulas.toList(), paragrafos.toList())
            }) { Text("Gerar Contrato PDF") }
        },
        dismissButton = { TextButton(onDismiss) { Text("Cancelar") } }
    )
}

@Composable
fun DialogEditarClausulas(
    clausulas: List<String>,
    paragrafos: List<Pair<Int, String>>,
    residencialId: String = RESIDENCIAL_LARA,
    onSalvar: (List<String>, List<Pair<Int, String>>) -> Unit,
    onDismiss: () -> Unit
) {
    val listaClausulas = remember { clausulas.toMutableStateList() }
    val listaParagrafos = remember { paragrafos.toMutableStateList() }
    var clausulaEditando by remember { mutableStateOf<Int?>(null) }
    var paragrafoEditando by remember { mutableStateOf<Int?>(null) }
    var textoEditando by remember { mutableStateOf("") }
    var clausulaPaiParagrafo by remember { mutableStateOf(1) }
    var mostrarAdicionarParagrafo by remember { mutableStateOf(false) }

    if (clausulaEditando != null) {
        AlertDialog(
            onDismissRequest = { clausulaEditando = null },
            title = { Text("Editar Cláusula ${ordinalPorExtenso(clausulaEditando!! + 1)}") },
            text = {
                OutlinedTextField(
                    textoEditando,
                    { textoEditando = it },
                    modifier = Modifier.fillMaxWidth().heightIn(max = 300.dp).verticalScroll(rememberScrollState()),
                    minLines = 5
                )
            },
            confirmButton = {
                Button({
                    listaClausulas[clausulaEditando!!] = textoEditando
                    clausulaEditando = null
                }) { Text("Salvar") }
            },
            dismissButton = { TextButton({ clausulaEditando = null }) { Text("Cancelar") } }
        )
        return
    }

    if (paragrafoEditando != null) {
        val idx = paragrafoEditando!!
        val atual = listaParagrafos.getOrNull(idx)
        AlertDialog(
            onDismissRequest = { paragrafoEditando = null },
            title = { Text("Editar Parágrafo (Cláusula ${ordinalPorExtenso(atual?.first ?: 1)})") },
            text = {
                Column(verticalArrangement = Arrangement.spacedBy(8.dp)) {
                    OutlinedTextField(
                        clausulaPaiParagrafo.toString(),
                        { clausulaPaiParagrafo = it.toIntOrNull() ?: 1 },
                        label = { Text("Cláusula pai (número)") },
                        keyboardOptions = KeyboardOptions(keyboardType = KeyboardType.Number),
                        singleLine = true
                    )
                    OutlinedTextField(
                        textoEditando,
                        { textoEditando = it },
                        modifier = Modifier.fillMaxWidth().heightIn(max = 250.dp).verticalScroll(rememberScrollState()),
                        minLines = 4
                    )
                }
            },
            confirmButton = {
                Button({
                    if (idx < listaParagrafos.size) {
                        listaParagrafos[idx] = Pair(clausulaPaiParagrafo, textoEditando)
                    }
                    paragrafoEditando = null
                }) { Text("Salvar") }
            },
            dismissButton = {
                Row {
                    TextButton({
                        if (idx < listaParagrafos.size) listaParagrafos.removeAt(idx)
                        paragrafoEditando = null
                    }) { Text("Excluir", color = MaterialTheme.colorScheme.error) }
                    TextButton({ paragrafoEditando = null }) { Text("Cancelar") }
                }
            }
        )
        return
    }

    if (mostrarAdicionarParagrafo) {
        AlertDialog(
            onDismissRequest = { mostrarAdicionarParagrafo = false },
            title = { Text("Novo Parágrafo") },
            text = {
                Column(verticalArrangement = Arrangement.spacedBy(8.dp)) {
                    OutlinedTextField(
                        clausulaPaiParagrafo.toString(),
                        { clausulaPaiParagrafo = it.toIntOrNull() ?: 1 },
                        label = { Text("Cláusula pai (número)") },
                        keyboardOptions = KeyboardOptions(keyboardType = KeyboardType.Number),
                        singleLine = true
                    )
                    OutlinedTextField(
                        textoEditando,
                        { textoEditando = it },
                        label = { Text("Texto do parágrafo") },
                        modifier = Modifier.fillMaxWidth().heightIn(max = 250.dp).verticalScroll(rememberScrollState()),
                        minLines = 4
                    )
                }
            },
            confirmButton = {
                Button({
                    if (textoEditando.isNotBlank()) {
                        listaParagrafos.add(Pair(clausulaPaiParagrafo, textoEditando))
                        textoEditando = ""
                        clausulaPaiParagrafo = 1
                        mostrarAdicionarParagrafo = false
                    }
                }) { Text("Adicionar") }
            },
            dismissButton = { TextButton({ mostrarAdicionarParagrafo = false }) { Text("Cancelar") } }
        )
        return
    }

    AlertDialog(
        onDismissRequest = onDismiss,
        title = { Text("✏️ Editar Cláusulas", fontWeight = FontWeight.Bold) },
        text = {
            Column(
                Modifier.fillMaxWidth().heightIn(max = 480.dp).verticalScroll(rememberScrollState()),
                verticalArrangement = Arrangement.spacedBy(6.dp)
            ) {
                Text("Toque em uma cláusula para editar. Os placeholders [VALOR_ALUGUEL], [DIA_VENCIMENTO], etc. serão substituídos automaticamente.",
                    style = MaterialTheme.typography.labelSmall, color = MaterialTheme.colorScheme.secondary)

                Text("CLÁUSULAS", fontWeight = FontWeight.Bold, color = MaterialTheme.colorScheme.primary)
                listaClausulas.forEachIndexed { i, c ->
                    OutlinedCard(
                        Modifier.fillMaxWidth().clickable {
                            clausulaEditando = i; textoEditando = c
                        }
                    ) {
                        Row(Modifier.padding(10.dp), verticalAlignment = Alignment.CenterVertically) {
                            Text("CLÁUSULA ${ordinalPorExtenso(i + 1)}", fontWeight = FontWeight.Bold, modifier = Modifier.weight(1f))
                            IconButton({
                                listaClausulas.removeAt(i)
                                val renumerados = listaParagrafos.mapNotNull {
                                    when { it.first == i + 1 -> null; it.first > i + 1 -> Pair(it.first - 1, it.second); else -> it }
                                }
                                listaParagrafos.clear(); listaParagrafos.addAll(renumerados)
                            }, modifier = Modifier.size(28.dp)) { Text("🗑️", fontSize = 12.sp) }
                        }
                        Text(c, style = MaterialTheme.typography.bodySmall, maxLines = 2, overflow = TextOverflow.Ellipsis)
                    }
                }

                Button(
                    onClick = {
                        listaClausulas.add("Nova cláusula aqui.")
                        clausulaEditando = listaClausulas.size - 1
                        textoEditando = "Nova cláusula aqui."
                    },
                    modifier = Modifier.fillMaxWidth()
                ) { Text("➕ Criar Nova Cláusula") }

                HorizontalDivider(Modifier.padding(vertical = 4.dp))
                Text("PARÁGRAFOS", fontWeight = FontWeight.Bold, color = MaterialTheme.colorScheme.primary)
                listaParagrafos.forEachIndexed { i, p ->
                    OutlinedCard(
                        Modifier.fillMaxWidth().clickable {
                            paragrafoEditando = i; textoEditando = p.second; clausulaPaiParagrafo = p.first
                        }
                    ) {
                        Column(Modifier.padding(10.dp)) {
                            Text("Cláusula ${ordinalPorExtenso(p.first)}", fontWeight = FontWeight.Bold, fontSize = 11.sp, color = MaterialTheme.colorScheme.secondary)
                            Text(p.second, style = MaterialTheme.typography.bodySmall, maxLines = 2, overflow = TextOverflow.Ellipsis)
                        }
                    }
                }

                OutlinedButton(
                    onClick = { mostrarAdicionarParagrafo = true },
                    modifier = Modifier.fillMaxWidth()
                ) { Text("➕ Adicionar Parágrafo") }

                TextButton(
                    onClick = {
                        listaClausulas.clear(); listaClausulas.addAll(obterClausulasPadrao(residencialId))
                        listaParagrafos.clear(); listaParagrafos.addAll(obterParagrafosPadrao(residencialId))
                    },
                    modifier = Modifier.fillMaxWidth()
                ) { Text("↩️ Restaurar Padrão", color = MaterialTheme.colorScheme.error) }
            }
        },
        confirmButton = { Button({ onSalvar(listaClausulas.toList(), listaParagrafos.toList()) }) { Text("Salvar") } },
        dismissButton = { TextButton(onDismiss) { Text("Cancelar") } }
    )
}

@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun DialogEditarDespesa(
    despesa: Despesa,
    onSalvar: (Despesa) -> Unit,
    onExcluir: (Despesa) -> Unit,
    onDismiss: () -> Unit
) {
    var data by remember { mutableStateOf(despesa.data) }
    var descricao by remember { mutableStateOf(despesa.descricao) }
    var valor by remember { mutableStateOf(formatarNumeroSemVirgulaPonto(despesa.valor)) }
    var referencia by remember { mutableStateOf(despesa.mesReferencia) }
    var destino by remember { mutableStateOf(despesa.destino.ifBlank { OPCOES_DESTINO_DESPESA.first() }) }
    var menuDestinoAberto by remember { mutableStateOf(false) }
    var mostrarConfirmacaoExcluir by remember { mutableStateOf(false) }

    if (mostrarConfirmacaoExcluir) {
        AlertDialog(
            onDismissRequest = { mostrarConfirmacaoExcluir = false },
            title = { Text("Confirmar exclusão", fontWeight = FontWeight.Bold) },
            text = { Text("Deseja realmente excluir a despesa \"$descricao\"?") },
            confirmButton = {
                Button({
                    onExcluir(despesa)
                    mostrarConfirmacaoExcluir = false
                    onDismiss()
                }, colors = ButtonDefaults.buttonColors(containerColor = MaterialTheme.colorScheme.error)) { Text("Excluir") }
            },
            dismissButton = { TextButton({ mostrarConfirmacaoExcluir = false }) { Text("Cancelar") } }
        )
        return
    }

    AlertDialog(
        onDismissRequest = onDismiss,
        title = { Text("✏️ Editar Despesa", fontWeight = FontWeight.Bold) },
        text = {
            Column(verticalArrangement = Arrangement.spacedBy(8.dp)) {
                OutlinedTextField(data, { data = it }, label = { Text("Data (ex: 07.12)") }, singleLine = true)
                OutlinedTextField(descricao, { descricao = it }, label = { Text("Descrição") }, singleLine = true)
                OutlinedTextField(valor, { valor = it }, label = { Text("Valor (R$)") }, keyboardOptions = KeyboardOptions(keyboardType = KeyboardType.Decimal), singleLine = true)
                OutlinedTextField(referencia, { referencia = it }, label = { Text("Mês de Referência") }, singleLine = true)
                ExposedDropdownMenuBox(expanded = menuDestinoAberto, onExpandedChange = { menuDestinoAberto = !menuDestinoAberto }) {
                    OutlinedTextField(
                        value = destino,
                        onValueChange = {},
                        readOnly = true,
                        label = { Text("Destino") },
                        trailingIcon = { ExposedDropdownMenuDefaults.TrailingIcon(expanded = menuDestinoAberto) },
                        modifier = Modifier.menuAnchor().fillMaxWidth()
                    )
                    ExposedDropdownMenuBox(
                        expanded = menuDestinoAberto,
                        onExpandedChange = { menuDestinoAberto = it }
                    ) {
                        OutlinedTextField(
                            value = destino,
                            onValueChange = { destino = it },
                            readOnly = false,
                            singleLine = true,
                            label = { Text("Destino") },
                            trailingIcon = {
                                ExposedDropdownMenuDefaults.TrailingIcon(expanded = menuDestinoAberto)
                            },
                            modifier = Modifier.menuAnchor().fillMaxWidth()
                        )
                        ExposedDropdownMenu(
                            expanded = menuDestinoAberto,
                            onDismissRequest = { menuDestinoAberto = false }
                        ) {
                            OPCOES_DESTINO_DESPESA.forEach { item ->
                                DropdownMenuItem(
                                    text = { Text(item) },
                                    onClick = {
                                        destino = item
                                        menuDestinoAberto = false
                                    }
                                )
                            }
                        }
                    }
                }
                Text("Se você mudar o mês de referência, a despesa será movida para o novo mês.",
                    style = MaterialTheme.typography.labelSmall, color = MaterialTheme.colorScheme.secondary)
            }
        },
        confirmButton = {
            Button({
                if (data.isNotBlank() && descricao.isNotBlank() && valor.isNotBlank()) {
                    val v = valor.replace(",", ".").toDoubleOrNull() ?: 0.0
                    val nova = despesa.copy(data = data, descricao = descricao, valor = v, mesReferencia = referencia.trim(), destino = destino)
                    onSalvar(nova)
                    onDismiss()
                }
            }) { Text("Salvar") }
        },
        dismissButton = {
            Row {
                TextButton({ mostrarConfirmacaoExcluir = true }) { Text("Excluir", color = MaterialTheme.colorScheme.error) }
                TextButton(onDismiss) { Text("Cancelar") }
            }
        }
    )
}

@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun AppResidencialAlugueis() {
    val context = LocalContext.current
    val prefs = remember { context.getSharedPreferences(PREFS_NAME, Context.MODE_PRIVATE) }
    var residencialAtivo by remember { mutableStateOf(prefs.getString(PREF_RESIDENCIAL_ATIVO, RESIDENCIAL_LARA) ?: RESIDENCIAL_LARA) }
    var estiloCartao by remember { mutableStateOf(prefs.getString(PREF_ESTILO_CARTAO, "padrao") ?: "padrao") }
    var versaoImagensApp by remember { mutableStateOf(0) }
    var unidades by remember { mutableStateOf(carregarUnidades(context)) }
    var faturasFechadas by remember { mutableStateOf(carregarFaturasFechadas(context)) }
    var historicoDocumentos by remember { mutableStateOf(carregarHistoricoDocumentos(context).sortedByDescending { it.timestamp }) }
    var contratosEncerrados by remember { mutableStateOf(carregarContratosEncerrados(context)) }
    var despesas by remember { mutableStateOf(carregarDespesas(context)) }
    var historicoPagamentos by remember { mutableStateOf(carregarHistoricoPagamentos(context)) }
    var menuConfigExpandido by remember { mutableStateOf(false) }
    var mostrarDialogHistoricoAtivos by remember { mutableStateOf(false) }
    var mostrarDialogContratosEncerrados by remember { mutableStateOf(false) }
    var mostrarDialogConfiguracoes by remember { mutableStateOf(false) }
    var mostrarDialogAppConfig by remember { mutableStateOf(false) }
    var mostrarDialogExtrasPdf by remember { mutableStateOf(false) }
    var mostrarDialogFinanceiro by remember { mutableStateOf(false) }
    var mostrarDialogNovaDespesa by remember { mutableStateOf(false) }
    var despesaEditando by remember { mutableStateOf<Despesa?>(null) }
    var mesDespesaSelecionado by remember { mutableStateOf(mesAtualFormatado()) }
    var mostrarDialogSobre by remember { mutableStateOf(false) }
    var mostrarDialogPublicidade by remember { mutableStateOf(false) }
    var mostrarDialogBackup by remember { mutableStateOf(false) }
    var mostrarDialogObraAtiva by remember { mutableStateOf(false) }
    var mostrarDialogCadastro by remember { mutableStateOf(false) }
    var mostrarDialogSelecionarUnidadeContrato by remember { mutableStateOf(false) }
    var unidadeParaContrato by remember { mutableStateOf<UnidadeResidencial?>(null) }
    var unidadeEmEdicao by remember { mutableStateOf<UnidadeResidencial?>(null) }
    var unidadeParaEncerrarContrato by remember { mutableStateOf<UnidadeResidencial?>(null) }
    var unidadeSelecionada by remember { mutableStateOf<UnidadeResidencial?>(null) }
    var unidadeDetalhesPopup by remember { mutableStateOf<UnidadeResidencial?>(null) }
    var unidadeContatoPopup by remember { mutableStateOf<UnidadeResidencial?>(null) }
    var unidadeHistoricoPopup by remember { mutableStateOf<UnidadeResidencial?>(null) }
    var documentoGerado by remember { mutableStateOf<DadosDocumentoGerado?>(null) }
    var unidadeParaComprovante by remember { mutableStateOf<UnidadeResidencial?>(null) }
    var faturaParaComprovante by remember { mutableStateOf<FaturaFechada?>(null) }
    var referenciaComprovanteAvulso by remember { mutableStateOf<String?>(null) }
    var updateUrl by remember { mutableStateOf("") }
    var updateDesc by remember { mutableStateOf("") }
    var showUpdateDialog by remember { mutableStateOf(false) }
    var verificandoAtualizacao by remember { mutableStateOf(false) }
    var isDownloading by remember { mutableStateOf(false) }
    var downloadProgress by remember { mutableStateOf(0) }
    val coroutineScope = rememberCoroutineScope()

    fun atualizarHistoricoOrdenado(novaLista: List<DocumentoHistorico>) {
        val ordenada = novaLista.sortedByDescending { it.timestamp }
        historicoDocumentos = ordenada
        salvarHistoricoDocumentos(context, ordenada)
    }
    fun registrarContratoFotosNoHistorico(
        unidadeId: String,
        imovel: String,
        locatario: String,
        cpf: String,
        caminhoPdf: String,
        descricao: String
    ) {
        if (historicoDocumentos.any { it.caminhoPdf == caminhoPdf }) return
        val novoDoc = DocumentoHistorico(
            unidadeId = unidadeId,
            imovel = imovel,
            locatario = locatario,
            cpf = cpf,
            tipo = "CONTRATO",
            titulo = "Contrato - $imovel",
            referencia = "Contrato",
            dataGeracao = dataHojeFormatada(),
            valorTotal = 0.0,
            texto = descricao,
            caminhoPdf = caminhoPdf,
            timestamp = System.currentTimeMillis()
        )
        atualizarHistoricoOrdenado(listOf(novoDoc) + historicoDocumentos)
    }

    val restoreLauncher = rememberLauncherForActivityResult(ActivityResultContracts.GetContent()) { uri ->
        if (uri != null) {
            val sucesso = restaurarBackupZip(context, uri)
            if (sucesso) {
                garantirResidenciaisAposRestauracao(context)
                residencialAtivo = prefs.getString(PREF_RESIDENCIAL_ATIVO, RESIDENCIAL_LARA) ?: RESIDENCIAL_LARA
                estiloCartao = prefs.getString(PREF_ESTILO_CARTAO, "padrao") ?: "padrao"
                versaoImagensApp++
                unidades = carregarUnidades(context)
                faturasFechadas = carregarFaturasFechadas(context)
                historicoDocumentos = carregarHistoricoDocumentos(context).sortedByDescending { it.timestamp }
                contratosEncerrados = carregarContratosEncerrados(context)
                despesas = carregarDespesas(context)
                historicoPagamentos = carregarHistoricoPagamentos(context)
                reagendarTodasNotificacoes(context, unidades)
                Toast.makeText(context, "Backup restaurado!", Toast.LENGTH_LONG).show()
            } else {
                Toast.makeText(context, "Falha ao restaurar backup.", Toast.LENGTH_LONG).show()
            }
        }
    }

    val launcherComprovante = rememberLauncherForActivityResult(ActivityResultContracts.OpenDocument()) { uri ->
        val u = unidadeParaComprovante
        val fat = faturaParaComprovante
        val refAvulsa = referenciaComprovanteAvulso
        val refAlvo = fat?.referencia ?: refAvulsa
        if (uri != null && u != null && refAlvo != null) {
            val antigo = historicoDocumentos.firstOrNull {
                !it.contratoEncerrado && it.unidadeId == u.id && it.tipo == "COMPROVANTE" && it.referencia == refAlvo
            }
            if (antigo != null) File(antigo.caminhoPdf).delete()
            val salvo = salvarComprovante(context, u.id, uri)
            if (salvo != null) {
                val valorRef = fat?.valorTotal ?: u.valorCaucao
                val novo = DocumentoHistorico(
                    unidadeId = u.id, imovel = u.imovel, locatario = u.locatario, cpf = u.cpf,
                    tipo = "COMPROVANTE", titulo = "Comprovante ($refAlvo) - ${u.imovel}",
                    referencia = refAlvo, dataGeracao = dataHojeFormatada(),
                    valorTotal = valorRef,
                    texto = "Comprovante de pagamento anexado referente à $refAlvo.",
                    caminhoPdf = salvo, timestamp = System.currentTimeMillis()
                )
                val filtrada = historicoDocumentos.filterNot {
                    !it.contratoEncerrado && it.unidadeId == u.id && it.tipo == "COMPROVANTE" && it.referencia == refAlvo
                }
                atualizarHistoricoOrdenado(listOf(novo) + filtrada)
                Toast.makeText(context, "Comprovante anexado!", Toast.LENGTH_LONG).show()
            } else {
                Toast.makeText(context, "Erro ao anexar comprovante.", Toast.LENGTH_SHORT).show()
            }
        }
        unidadeParaComprovante = null
        faturaParaComprovante = null
        referenciaComprovanteAvulso = null
    }

    val permissaoNotificacaoLauncher = rememberLauncherForActivityResult(ActivityResultContracts.RequestPermission()) { concedida ->
        if (concedida) reagendarTodasNotificacoes(context, unidades)
    }

    LaunchedEffect(Unit) {
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.TIRAMISU) {
            val jaTem = ContextCompat.checkSelfPermission(context, Manifest.permission.POST_NOTIFICATIONS) == PackageManager.PERMISSION_GRANTED
            if (!jaTem) permissaoNotificacaoLauncher.launch(Manifest.permission.POST_NOTIFICATIONS) else reagendarTodasNotificacoes(context, unidades)
        } else reagendarTodasNotificacoes(context, unidades)
        val agoraUpdate = System.currentTimeMillis()
        val ultimaVerificacao = prefs.getLong(PREF_ULTIMA_VERIFICACAO_UPDATE, 0L)
        if (agoraUpdate - ultimaVerificacao >= INTERVALO_VERIFICACAO_UPDATE_MS) {
            prefs.edit().putLong(PREF_ULTIMA_VERIFICACAO_UPDATE, agoraUpdate).apply()
            verificandoAtualizacao = true
            verificarAtualizacao(
                context = context,
                onUpdateAvailable = { url, desc -> verificandoAtualizacao = false; updateUrl = url; updateDesc = desc; showUpdateDialog = true },
                onNoUpdate = { verificandoAtualizacao = false },
                onError = { msg -> verificandoAtualizacao = false; android.util.Log.w("Atualizacao", msg) }
            )
        }
        val ultimoBackup = prefs.getString(PREF_ULTIMO_BACKUP, "")
        val hoje = dataHojeFormatada()
        if (ultimoBackup != hoje) {
            coroutineScope.launch(Dispatchers.IO) {
                if (gerarBackupZip(context, "MeusImoveis_Backup_Auto.zip") != null) {
                    prefs.edit().putString(PREF_ULTIMO_BACKUP, hoje).apply()
                }
            }
        }
        val calHoje = Calendar.getInstance()
        val mesHoje = mesAtualFormatado()
        if (calHoje.get(Calendar.DAY_OF_MONTH) == 1 && prefs.getString(PREF_ULTIMO_RELATORIO_MENSAL, "") != mesHoje) {
            prefs.edit().putString(PREF_ULTIMO_RELATORIO_MENSAL, mesHoje).apply()
            mostrarDialogFinanceiro = true
        }
    }

    val unidadesFiltradas = remember(unidades, residencialAtivo, faturasFechadas) {
        unidades.filter { it.residencialId == residencialAtivo }.sortedWith(compareBy(
            { faturasFechadas[it.id]?.pago ?: false },
            { extrairDiaVencimento(it.vencimentoTexto) },
            { it.imovel.lowercase() }
        ))
    }

    val idsUnidadesResidencialAtivo = remember(unidades, contratosEncerrados, residencialAtivo) {
        (unidades.filter { it.residencialId == residencialAtivo }.map { it.id } +
            contratosEncerrados.filter { it.unidade.residencialId == residencialAtivo }.map { it.unidade.id }).toSet()
    }

    val historicoAtivos = remember(historicoDocumentos, idsUnidadesResidencialAtivo) {
        historicoDocumentos
            .filterNot { it.contratoEncerrado }
            .filter { it.unidadeId in idsUnidadesResidencialAtivo }
            .sortedByDescending { it.timestamp }
    }

    val contratosEncerradosDoResidencial = remember(contratosEncerrados, residencialAtivo) {
        contratosEncerrados.filter { it.unidade.residencialId == residencialAtivo }
    }

    val tituloApp = nomeResidencialPara(context, residencialAtivo)

    fun processarPagamentoEGerarRecibo(unidade: UnidadeResidencial, fatura: FaturaFechada) {
        val hoje = dataHojeFormatada()
        val faturaPaga = fatura.copy(pago = true, dataPagamento = hoje)
        val atualizadas = faturasFechadas.toMutableMap().apply { put(unidade.id, faturaPaga) }.toMap()
        faturasFechadas = atualizadas
        salvarFaturasFechadas(context, atualizadas)
        val novoRegistro = RegistroPagamento(
            unidadeId = unidade.id, imovel = unidade.imovel, locatario = unidade.locatario,
            mesReferencia = fatura.referencia, valor = fatura.valorTotal,
            status = "PAGO", dataPagamento = hoje, timestamp = System.currentTimeMillis()
        )
        val filtrada = historicoPagamentos.filterNot {
            it.unidadeId == unidade.id && it.mesReferencia.equals(fatura.referencia, ignoreCase = true)
        }
        historicoPagamentos = listOf(novoRegistro) + filtrada
        salvarHistoricoPagamentos(context, historicoPagamentos)
        cancelarAlarmeUnico(context, unidade.id, TIPO_NOTIF_LEMBRETE)
        documentoGerado = criarDocumentoReciboDaFatura(context, unidade, faturaPaga, hoje)
        Toast.makeText(context, "Pagamento confirmado! Gerando recibo...", Toast.LENGTH_SHORT).show()
    }

    fun acionarVerificacaoAtualizacaoManual() {
        if (verificandoAtualizacao) {
            Toast.makeText(context, "Verificação em andamento. Aguarde.", Toast.LENGTH_SHORT).show()
            return
        }
        verificandoAtualizacao = true
        prefs.edit().putLong(PREF_ULTIMA_VERIFICACAO_UPDATE, System.currentTimeMillis()).apply()
        Toast.makeText(context, "Verificando...", Toast.LENGTH_SHORT).show()
        verificarAtualizacao(
            context = context,
            onUpdateAvailable = { url, desc -> verificandoAtualizacao = false; updateUrl = url; updateDesc = desc; showUpdateDialog = true },
            onNoUpdate = { verificandoAtualizacao = false; Toast.makeText(context, "Você já está na última versão.", Toast.LENGTH_SHORT).show() },
            onError = { msgErro -> verificandoAtualizacao = false; Toast.makeText(context, msgErro, Toast.LENGTH_SHORT).show() }
        )
    }

    Scaffold(
        containerColor = ComposeColor.Transparent,
        topBar = {
            TopAppBar(
                title = { Column { Text("Kitnets", fontWeight = FontWeight.Bold); Text(tituloApp, style = MaterialTheme.typography.bodySmall) } },
                actions = {
                    Box {
                        TextButton(onClick = { menuConfigExpandido = true }) { Text("Menu ▾", fontWeight = FontWeight.SemiBold) }
                        DropdownMenu(expanded = menuConfigExpandido, onDismissRequest = { menuConfigExpandido = false }) {
                            DropdownMenuItem(text = { Text("⚙️ Configurações do App") }, onClick = { menuConfigExpandido = false; mostrarDialogAppConfig = true })
                            DropdownMenuItem(text = { Text("⚙️ Config De Todos os Contratos") }, onClick = { menuConfigExpandido = false; mostrarDialogConfiguracoes = true })
                            DropdownMenuItem(text = { Text("📄 Histórico (${historicoAtivos.size})") }, onClick = { menuConfigExpandido = false; mostrarDialogHistoricoAtivos = true })
                            DropdownMenuItem(text = { Text("💲 Financeiro") }, onClick = { menuConfigExpandido = false; mostrarDialogFinanceiro = true })
                            DropdownMenuItem(text = { Text("📝 Criar Documento de Contrato") }, onClick = { menuConfigExpandido = false; mostrarDialogSelecionarUnidadeContrato = true })
                            DropdownMenuItem(text = { Text("🚫 Contratos encerrados (${contratosEncerradosDoResidencial.size})") }, onClick = { menuConfigExpandido = false; mostrarDialogContratosEncerrados = true })
                            DropdownMenuItem(text = { Text("🏗️ Obra ativa") }, onClick = { menuConfigExpandido = false; mostrarDialogObraAtiva = true })
                            DropdownMenuItem(text = { Text("☁️ Backup") }, onClick = { menuConfigExpandido = false; mostrarDialogBackup = true })
                            DropdownMenuItem(text = { Text("🔄 Atualizações") }, onClick = { menuConfigExpandido = false; acionarVerificacaoAtualizacaoManual() })
                            DropdownMenuItem(text = { Text("🧰 Extras") }, onClick = { menuConfigExpandido = false; mostrarDialogExtrasPdf = true })
                            DropdownMenuItem(text = { Text("📣 Publicidade") }, onClick = { menuConfigExpandido = false; mostrarDialogPublicidade = true })
                            DropdownMenuItem(text = { Text("ℹ️ Sobre o app") }, onClick = { menuConfigExpandido = false; mostrarDialogSobre = true })
                        }
                    }
                },
                colors = TopAppBarDefaults.topAppBarColors(containerColor = MaterialTheme.colorScheme.primaryContainer.copy(alpha = 0.95f), titleContentColor = MaterialTheme.colorScheme.onPrimaryContainer)
            )
        },
        floatingActionButton = {
            FloatingActionButton(onClick = { mostrarDialogCadastro = true }, containerColor = MaterialTheme.colorScheme.primary, contentColor = MaterialTheme.colorScheme.onPrimary) {
                Text("+ novo contrato", fontWeight = FontWeight.SemiBold, modifier = Modifier.padding(horizontal = 16.dp))
            }
        }
    ) { paddingValues ->
        Box(modifier = Modifier.fillMaxSize()) {
            FundoResidencialDecorativo(context, residencialAtivo, versaoImagensApp)
            if (unidadesFiltradas.isEmpty()) {
                Box(modifier = Modifier.fillMaxSize().padding(paddingValues).padding(24.dp), contentAlignment = Alignment.Center) {
                    ElevatedCard(colors = CardDefaults.elevatedCardColors(containerColor = MaterialTheme.colorScheme.surface.copy(alpha = 0.94f))) {
                        Column(modifier = Modifier.padding(24.dp), horizontalAlignment = Alignment.CenterHorizontally) {
                            Text("Nenhum contrato ativo", style = MaterialTheme.typography.titleMedium, fontWeight = FontWeight.Bold)
                            Spacer(Modifier.height(8.dp))
                            Text("Toque em '+ novo contrato' para cadastrar.", style = MaterialTheme.typography.bodyMedium)
                        }
                    }
                }
            } else {
                LazyColumn(modifier = Modifier.fillMaxSize().padding(paddingValues).padding(horizontal = 16.dp, vertical = 12.dp), verticalArrangement = Arrangement.spacedBy(12.dp)) {
                    unidadesFiltradas.forEach { unidade ->
                        val faturaAtual = faturasFechadas[unidade.id]
                        val reciboExistente = faturaAtual?.let { fat ->
                            historicoDocumentos.firstOrNull {
                                !it.contratoEncerrado && it.unidadeId == unidade.id && it.tipo == "RECIBO" && it.referencia == fat.referencia && File(it.caminhoPdf).exists()
                            }
                        } ?: historicoDocumentos.firstOrNull {
                            !it.contratoEncerrado && it.unidadeId == unidade.id && it.tipo == "RECIBO" && it.referencia.startsWith("Aluguel Caução") && File(it.caminhoPdf).exists()
                        }
                        val comprovanteExistente = faturaAtual?.let { fat ->
                            historicoDocumentos.firstOrNull {
                                !it.contratoEncerrado && it.unidadeId == unidade.id && it.tipo == "COMPROVANTE" && it.referencia == fat.referencia && File(it.caminhoPdf).exists()
                            }
                        } ?: historicoDocumentos.firstOrNull {
                            !it.contratoEncerrado && it.unidadeId == unidade.id && it.tipo == "COMPROVANTE" && it.referencia.startsWith("Aluguel Caução") && File(it.caminhoPdf).exists()
                        }
                        item(key = unidade.id) {
                            CartaoUnidade(
                                unidade = unidade,
                                faturaFechada = faturaAtual,
                                estiloCartao = estiloCartao,
                                temReciboGerado = reciboExistente != null,
                                temComprovante = comprovanteExistente != null,
                                caminhoComprovante = comprovanteExistente?.caminhoPdf ?: "",
                                onMostrarRecibo = {
                                    if (reciboExistente != null) abrirPdfComFileProvider(context, reciboExistente.caminhoPdf, "Mostrar Recibo")
                                    else Toast.makeText(context, "Recibo não encontrado.", Toast.LENGTH_SHORT).show()
                                },
                                onMostrarComprovante = {
                                    if (comprovanteExistente != null) abrirPdfComFileProvider(context, comprovanteExistente.caminhoPdf, "Comprovante")
                                    else Toast.makeText(context, "Comprovante não encontrado.", Toast.LENGTH_SHORT).show()
                                },
                                onCompartilharComprovante = {
                                    if (comprovanteExistente != null) compartilharPdfComFileProvider(context, File(comprovanteExistente.caminhoPdf))
                                    else Toast.makeText(context, "Comprovante não encontrado.", Toast.LENGTH_SHORT).show()
                                },
                                onEditar = { unidadeEmEdicao = unidade },
                                onMostrarDetalhes = { unidadeDetalhesPopup = unidade },
                                onMostrarContato = { unidadeContatoPopup = unidade },
                                onMostrarHistoricoPagamentos = { unidadeHistoricoPopup = unidade },
                                onGerarFatura = { unidadeSelecionada = unidade },
                                onGerarRecibo = {
                                    if (faturaAtual != null) documentoGerado = criarDocumentoReciboDaFatura(context, unidade, faturaAtual)
                                    else if (unidade.valorCaucao > 0.0) documentoGerado = criarDocumentoReciboCaucao(context, unidade, unidade.valorCaucao, unidade.dataPagamentoCaucao)
                                    else { Toast.makeText(context, "Feche uma fatura primeiro.", Toast.LENGTH_LONG).show(); unidadeSelecionada = unidade }
                                },
                                onMostrarFatura = {
                                    val doc = historicoDocumentos.firstOrNull { !it.contratoEncerrado && it.unidadeId == unidade.id && it.tipo == "FATURA" && File(it.caminhoPdf).exists() }
                                    if (doc != null) abrirPdfComFileProvider(context, doc.caminhoPdf, "Mostrar Fatura") else Toast.makeText(context, "Arquivo não encontrado.", Toast.LENGTH_SHORT).show()
                                },
                                onCompartilharFatura = {
                                    val doc = historicoDocumentos.firstOrNull { !it.contratoEncerrado && it.unidadeId == unidade.id && it.tipo == "FATURA" && File(it.caminhoPdf).exists() }
                                    if (doc != null) compartilharPdfComFileProvider(context, File(doc.caminhoPdf))
                                    else Toast.makeText(context, "Fatura não encontrada.", Toast.LENGTH_SHORT).show()
                                },
                                onEnviarFaturaWhatsApp = {
                                    val doc = historicoDocumentos.firstOrNull { !it.contratoEncerrado && it.unidadeId == unidade.id && it.tipo == "FATURA" && File(it.caminhoPdf).exists() }
                                    if (doc != null) enviarPdfWhatsApp(context, File(doc.caminhoPdf), unidade)
                                    else Toast.makeText(context, "Fatura não encontrada.", Toast.LENGTH_SHORT).show()
                                },
                                onCompartilharRecibo = {
                                    if (reciboExistente != null) compartilharPdfComFileProvider(context, File(reciboExistente.caminhoPdf))
                                    else Toast.makeText(context, "Recibo não encontrado.", Toast.LENGTH_SHORT).show()
                                },
                                onEnviarReciboWhatsApp = {
                                    if (reciboExistente != null) enviarPdfWhatsApp(context, File(reciboExistente.caminhoPdf), unidade)
                                    else Toast.makeText(context, "Recibo não encontrado.", Toast.LENGTH_SHORT).show()
                                },
                                onMarcarPago = { faturaAtual?.let { processarPagamentoEGerarRecibo(unidade, it) } },
                                onAnexarComprovante = {
                                    val fat = faturaAtual
                                    if (fat != null && fat.pago) {
                                        unidadeParaComprovante = unidade
                                        faturaParaComprovante = fat
                                        referenciaComprovanteAvulso = null
                                        launcherComprovante.launch(arrayOf("application/pdf", "image/*"))
                                    } else {
                                        Toast.makeText(context, "Marque a fatura como PAGA para anexar comprovante.", Toast.LENGTH_SHORT).show()
                                    }
                                },
                                onVisualizarContrato = { abrirPdfComFileProvider(context, unidade.caminhoContratoPdf, "Visualizar contrato") },
                                onBaixarContrato = { baixarContratoParaDownloads(context, unidade) },
                                onExcluir = {
                                    cancelarNotificacoesUnidade(context, unidade.id)
                                    if (unidade.caminhoContratoPdf.isNotBlank()) File(unidade.caminhoContratoPdf).delete()
                                    val atualizada = unidades.filterNot { it.id == unidade.id }; unidades = atualizada; salvarUnidades(context, atualizada)
                                    val faturasAtualizadas = faturasFechadas.toMutableMap().apply { remove(unidade.id) }.toMap(); faturasFechadas = faturasAtualizadas; salvarFaturasFechadas(context, faturasAtualizadas)
                                }
                            )
                        }
                    }
                    item { Spacer(Modifier.height(80.dp)) }
                }
            }
        }

        if (mostrarDialogAppConfig) {
            DialogConfiguracoesApp(
                residencialAtivo = residencialAtivo,
                estiloCartao = estiloCartao,
                onEstiloCartaoAlterado = { estiloCartao = it },
                onMudarResidencial = { novo -> residencialAtivo = novo; prefs.edit().putString(PREF_RESIDENCIAL_ATIVO, novo).apply() },
                onImagensAlteradas = { versaoImagensApp++ },
                onDismiss = {
                    mostrarDialogAppConfig = false
                    estiloCartao = prefs.getString(PREF_ESTILO_CARTAO, "padrao") ?: "padrao"
                }
            )
        }
        if (mostrarDialogBackup) {
            DialogBackupCompleto(
                onDismiss = { mostrarDialogBackup = false },
                onRestore = { restoreLauncher.launch("*/*") },
                onShare = {
                    coroutineScope.launch(Dispatchers.IO) {
                        val zip = gerarBackupZip(context, "MeusImoveis_Backup_Manual.zip")
                        withContext(Dispatchers.Main) {
                            if (zip != null) compartilharArquivoZip(context, zip) else Toast.makeText(context, "Erro ao gerar backup.", Toast.LENGTH_SHORT).show()
                        }
                    }
                },
                onBackupLocal = {
                    coroutineScope.launch(Dispatchers.IO) {
                        if (gerarBackupZip(context, "MeusImoveis_Backup_Manual.zip") != null) {
                            withContext(Dispatchers.Main) { Toast.makeText(context, "Backup completo salvo em Downloads!", Toast.LENGTH_LONG).show() }
                        }
                    }
                }
            )
        }
        if (mostrarDialogConfiguracoes) {
            DialogConfiguracoesGlobais(unidadesFiltradas, { mostrarDialogConfiguracoes = false }) { pix, nome, cpf, agua, energia ->
                val aguaD = agua.replace(",", ".").toDoubleOrNull() ?: 35.0; val energiaD = energia.replace(",", ".").toDoubleOrNull() ?: 1.21
                val dadosAtuais = carregarDadosLocador(context, residencialAtivo)
                salvarDadosLocador(context, residencialAtivo, dadosAtuais.copy(nomeLocador = nome, cpfLocador = cpf))
                salvarConfigContratos(context, residencialAtivo, pix, aguaD, energiaD)
                val atualizadas = unidades.map { if (it.residencialId == residencialAtivo) it.copy(chavePix = pix, valorAgua = aguaD, tarifaEnergia = energiaD) else it }
                unidades = atualizadas; salvarUnidades(context, atualizadas); reagendarTodasNotificacoes(context, atualizadas)
                Toast.makeText(context, "Configurações aplicadas somente a ${tituloApp}.", Toast.LENGTH_SHORT).show()
            }
        }
        if (mostrarDialogFinanceiro) {
            val idsAtivos = unidades.filter { it.residencialId == residencialAtivo }.map { it.id }.toSet()
            val idsEncerrados = contratosEncerrados.filter { it.unidade.residencialId == residencialAtivo }.map { it.unidade.id }.toSet()
            val todosIds = idsAtivos + idsEncerrados
            val unidadesResidencial = unidades.filter { it.residencialId == residencialAtivo }
            val encerradosResidencial = contratosEncerrados.filter { it.unidade.residencialId == residencialAtivo }

            DialogFinanceiro(
                tituloResidencial = tituloApp,
                residencialId = residencialAtivo,
                faturas = faturasFechadas.values.filter { it.unidadeId in todosIds },
                despesas = despesas.filter { it.residencialId == residencialAtivo },
                unidadesResidencial = unidadesResidencial,
                encerradosResidencial = encerradosResidencial,
                onDismiss = { mostrarDialogFinanceiro = false },
                onNovaDespesaClick = { mesRef -> mesDespesaSelecionado = mesRef; mostrarDialogNovaDespesa = true },
                onEditarDespesaClick = { despesa -> despesaEditando = despesa }
            )
        }
        if (mostrarDialogNovaDespesa) {
            DialogNovaDespesa(
                mesPadrao = mesDespesaSelecionado,
                onDismiss = { mostrarDialogNovaDespesa = false },
                onSalvar = { data, desc, valor, ref, dest ->
                    val v = valor.replace(",", ".").toDoubleOrNull() ?: 0.0
                    val novaDespesa = Despesa(residencialId = residencialAtivo, data = data, descricao = desc, valor = v, mesReferencia = ref.trim(), destino = dest)
                    val atualizadas = despesas + novaDespesa
                    despesas = atualizadas; salvarDespesas(context, atualizadas); mostrarDialogNovaDespesa = false
                }
            )
        }
        despesaEditando?.let { despesa ->
            DialogEditarDespesa(
                despesa = despesa,
                onSalvar = { nova ->
                    val atualizadas = despesas.map { if (it.id == nova.id) nova else it }
                    despesas = atualizadas; salvarDespesas(context, atualizadas)
                    despesaEditando = null
                },
                onExcluir = { paraExcluir ->
                    val atualizadas = despesas.filterNot { it.id == paraExcluir.id }
                    despesas = atualizadas; salvarDespesas(context, atualizadas)
                    despesaEditando = null
                },
                onDismiss = { despesaEditando = null }
            )
        }
        if (mostrarDialogSobre) DialogSobreApp(residencialAtivo, { mostrarDialogSobre = false })
        if (mostrarDialogPublicidade) DialogPublicidade(residencialAtivo, { mostrarDialogPublicidade = false })
        if (mostrarDialogObraAtiva) DialogObraAtiva { mostrarDialogObraAtiva = false }
        if (mostrarDialogExtrasPdf) {
            DialogExtrasPdf(onDismiss = { mostrarDialogExtrasPdf = false })
        }

        if (mostrarDialogSelecionarUnidadeContrato) {
            DialogSelecionarUnidadeContrato(
                unidades = unidadesFiltradas,
                onSelecionar = { u -> mostrarDialogSelecionarUnidadeContrato = false; unidadeParaContrato = u },
                onDismiss = { mostrarDialogSelecionarUnidadeContrato = false }
            )
        }

        unidadeParaContrato?.let { u ->
            DialogCriarContrato(
                unidade = u,
                residencialId = residencialAtivo,
                onGerarContrato = { unidadeTemp, dados, clausulas, paragrafos ->
                    coroutineScope.launch(Dispatchers.IO) {
                        val pdf = gerarContratoPdf(context, unidadeTemp, dados, clausulas, paragrafos)
                        withContext(Dispatchers.Main) {
                            if (pdf != null) {
                                val novoDoc = DocumentoHistorico(
                                    unidadeId = unidadeTemp.id, imovel = unidadeTemp.imovel, locatario = unidadeTemp.locatario, cpf = unidadeTemp.cpf,
                                    tipo = "CONTRATO", titulo = "Contrato - ${unidadeTemp.imovel}", referencia = "Contrato",
                                    dataGeracao = dataHojeFormatada(), valorTotal = 0.0,
                                    texto = "Contrato de locação gerado para ${unidadeTemp.locatario}.",
                                    caminhoPdf = pdf.absolutePath, timestamp = System.currentTimeMillis()
                                )
                                atualizarHistoricoOrdenado(listOf(novoDoc) + historicoDocumentos)
                                unidadeParaContrato = null
                                abrirPdfComFileProvider(context, pdf.absolutePath, "Contrato Gerado")
                                Toast.makeText(context, "Contrato gerado e salvo no Histórico!", Toast.LENGTH_LONG).show()
                            } else {
                                Toast.makeText(context, "Erro ao gerar contrato.", Toast.LENGTH_SHORT).show()
                            }
                        }
                    }
                },
                onDismiss = { unidadeParaContrato = null }
            )
        }

        unidadeDetalhesPopup?.let { u ->
            AlertDialog(onDismissRequest = { unidadeDetalhesPopup = null }, title = { Text("Detalhes Contrato", fontWeight = FontWeight.Bold) }, text = {
                Column(verticalArrangement = Arrangement.spacedBy(8.dp)) {
                    Text("Início Contrato: ${u.inicioContrato}", style = MaterialTheme.typography.bodyMedium)
                    Text("Fim Contrato: ${u.vencimentoContrato}", style = MaterialTheme.typography.bodyMedium)
                    Text("Data Limite Moradia: ${u.dataLimiteMoradia.ifBlank { "Não informada" }}", style = MaterialTheme.typography.bodyMedium)
                    Text("Valor Pago Aluguel Caução: ${formatarMoeda(u.valorCaucao)}", style = MaterialTheme.typography.bodyMedium)
                }
            }, confirmButton = { TextButton({ unidadeDetalhesPopup = null }) { Text("Fechar") } })
        }

        unidadeContatoPopup?.let { u ->
            DialogContatoLocatario(
                unidade = u,
                onDismiss = { unidadeContatoPopup = null }
            )
        }

        unidadeHistoricoPopup?.let { u ->
            unidadeHistoricoPopup?.let { u ->
                val comprovanteCaucao = historicoDocumentos.firstOrNull {
                    !it.contratoEncerrado &&
                            it.unidadeId == u.id &&
                            it.tipo == "COMPROVANTE" &&
                            it.referencia.startsWith("Aluguel Caução") &&
                            File(it.caminhoPdf).exists()
                }
                DialogHistoricoPagamentos(
                    unidade = u,
                    registros = historicoPagamentos.filter { it.unidadeId == u.id }.sortedByDescending { it.timestamp },
                    temComprovanteCaucao = comprovanteCaucao != null,
                    onAnexarComprovanteCaucao = {
                        unidadeParaComprovante = u
                        faturaParaComprovante = null
                        referenciaComprovanteAvulso = "Aluguel Caução"
                        launcherComprovante.launch(arrayOf("application/pdf", "image/*"))
                    },
                    onVisualizarComprovanteCaucao = {
                        if (comprovanteCaucao != null) {
                            abrirPdfComFileProvider(context, comprovanteCaucao.caminhoPdf, "Comprovante Caução")
                        }
                    },
                    onCompartilharComprovanteCaucao = {
                        if (comprovanteCaucao != null) {
                            compartilharPdfComFileProvider(context, File(comprovanteCaucao.caminhoPdf))
                        }
                    },
                    onDismiss = { unidadeHistoricoPopup = null }
                )
            }
        }

        if (mostrarDialogCadastro) DialogFormularioUnidade(
            unidadeInicial = null,
            residencialAtivo = residencialAtivo,
            onDismiss = { mostrarDialogCadastro = false },
            onEncerrarContrato = null,
            onContratoFotosGerado = { unidadeIdGerado, _, caminho, im, loc, cpfVal ->
                registrarContratoFotosNoHistorico(
                    unidadeId = unidadeIdGerado,
                    imovel = im,
                    locatario = loc,
                    cpf = cpfVal,
                    caminhoPdf = caminho,
                    descricao = "Contrato gerado por fotos para $loc."
                )
            },
            onSalvar = { nova, gerarRecibo ->
                val atualizada = unidades + nova; unidades = atualizada; salvarUnidades(context, atualizada); agendarNotificacoesUnidade(context, nova); mostrarDialogCadastro = false
                if (nova.valorCaucao > 0.0) {
                    historicoPagamentos = registrarPagamentoCaucaoSeAplicavel(historicoPagamentos, nova)
                    salvarHistoricoPagamentos(context, historicoPagamentos)
                }
                if (gerarRecibo && nova.valorCaucao > 0.0) documentoGerado = criarDocumentoReciboCaucao(context, nova, nova.valorCaucao, nova.dataPagamentoCaucao)
            }
        )

        unidadeEmEdicao?.let { editando -> DialogFormularioUnidade(
            unidadeInicial = editando,
            residencialAtivo = residencialAtivo,
            onDismiss = { unidadeEmEdicao = null },
            onEncerrarContrato = { unidadeEmEdicao = null; unidadeParaEncerrarContrato = editando },
            onContratoFotosGerado = { unidadeIdGerado, _, caminho, im, loc, cpfVal ->
                registrarContratoFotosNoHistorico(
                    unidadeId = unidadeIdGerado,
                    imovel = im,
                    locatario = loc,
                    cpf = cpfVal,
                    caminhoPdf = caminho,
                    descricao = "Contrato atualizado por fotos para $loc."
                )
            },
            onSalvar = { u, gerarRecibo ->
                val atualizada = unidades.map { if (it.id == u.id) u else it }; unidades = atualizada; salvarUnidades(context, atualizada); agendarNotificacoesUnidade(context, u); unidadeEmEdicao = null; Toast.makeText(context, "Contrato atualizado!", Toast.LENGTH_SHORT).show()
                if (u.valorCaucao > 0.0) {
                    historicoPagamentos = registrarPagamentoCaucaoSeAplicavel(historicoPagamentos, u)
                    salvarHistoricoPagamentos(context, historicoPagamentos)
                }
                if (gerarRecibo && u.valorCaucao > 0.0) documentoGerado = criarDocumentoReciboCaucao(context, u, u.valorCaucao, u.dataPagamentoCaucao)
            }
        )}

        unidadeParaEncerrarContrato?.let { ue ->
            AlertDialog(onDismissRequest = { unidadeParaEncerrarContrato = null }, title = { Text("Encerrar Contrato") }, text = { Text("Deseja encerrar o contrato? Os documentos ficarão agrupados.") },
                confirmButton = { Button({ cancelarNotificacoesUnidade(context, ue.id); val data = dataHojeFormatada()
                    val novo = ContratoEncerradoRegistro(id = "${ue.id}_${System.currentTimeMillis()}", unidade = ue, dataEncerramento = data, documentos = historicoDocumentos.filter { it.unidadeId == ue.id }.map { it.copy(contratoEncerrado = true, dataEncerramentoContrato = data) })
                    contratosEncerrados = listOf(novo) + contratosEncerrados; salvarContratosEncerrados(context, contratosEncerrados)
                    atualizarHistoricoOrdenado(historicoDocumentos.filterNot { it.unidadeId == ue.id })
                    unidades = unidades.filterNot { it.id == ue.id }; salvarUnidades(context, unidades)
                    unidadeParaEncerrarContrato = null; Toast.makeText(context, "Encerrado!", Toast.LENGTH_SHORT).show()
                }, colors = ButtonDefaults.buttonColors(containerColor = MaterialTheme.colorScheme.error)) { Text("Confirmar") } }, dismissButton = { TextButton({ unidadeParaEncerrarContrato = null }) { Text("Cancelar") } })
        }

        unidadeSelecionada?.let { atual ->
            DialogLancamentoMensal(atual, faturasFechadas[atual.id], { unidadeSelecionada = null }, { doc, fatura, leitura ->
                unidades = unidades.map { if (it.id == atual.id) it.copy(ultimaLeitura = leitura) else it }; salvarUnidades(context, unidades)
                faturasFechadas = faturasFechadas.toMutableMap().apply { put(atual.id, fatura) }.toMap(); salvarFaturasFechadas(context, faturasFechadas)
                unidadeSelecionada = null; documentoGerado = doc
            }, { f -> unidadeSelecionada = null; processarPagamentoEGerarRecibo(atual, f) }, { d -> unidadeSelecionada = null; documentoGerado = d })
        }

        documentoGerado?.let { doc ->
            DialogDocumentoGerado(doc, { dg, file ->
                val novo = DocumentoHistorico(
                    unidadeId = dg.unidade.id, imovel = dg.unidade.imovel, locatario = dg.unidade.locatario, cpf = dg.unidade.cpf,
                    tipo = dg.tipo, titulo = dg.titulo, referencia = dg.referencia, dataGeracao = dataHojeFormatada(),
                    valorTotal = dg.valorTotal, texto = dg.texto, caminhoPdf = file.absolutePath, timestamp = System.currentTimeMillis()
                )
                val filtrada = historicoDocumentos.filterNot { it.unidadeId == novo.unidadeId && it.tipo == novo.tipo && it.referencia == novo.referencia }
                atualizarHistoricoOrdenado(listOf(novo) + filtrada)
                if (dg.ehReciboCaucao) {
                    historicoPagamentos = registrarPagamentoCaucaoSeAplicavel(historicoPagamentos, dg.unidade)
                    salvarHistoricoPagamentos(context, historicoPagamentos)
                }
            }, { documentoGerado = null })
        }

        if (mostrarDialogHistoricoAtivos) {
            DialogHistoricoDocumentos(
                titulo = "Histórico", subtitulo = "Docs dos contratos ativos (mais recente primeiro).",
                itens = historicoAtivos, vazioMensagem = "Nenhum.",
                onExcluir = { doc -> File(doc.caminhoPdf).delete(); atualizarHistoricoOrdenado(historicoDocumentos.filterNot { it.id == doc.id }) },
                onDismiss = { mostrarDialogHistoricoAtivos = false }
            )
        }
        if (mostrarDialogContratosEncerrados) DialogContratosEncerradosAgrupados(contratosEncerradosDoResidencial, { mostrarDialogContratosEncerrados = false })
    }
}

private fun enviarPdfWhatsApp(context: Context, pdfFile: File, unidade: UnidadeResidencial) {
    try {
        val numeroLimpo = unidade.contato.replace(Regex("[^0-9]"), "").let { if (it.startsWith("55")) it else "55$it" }
        val uri = FileProvider.getUriForFile(context, "${context.packageName}.fileprovider", pdfFile)
        val intent = Intent(Intent.ACTION_SEND).apply {
            type = "application/pdf"
            putExtra(Intent.EXTRA_STREAM, uri)
            setPackage("com.whatsapp")
            putExtra("jid", "${numeroLimpo}@s.whatsapp.net")
            putExtra(Intent.EXTRA_TEXT, "Oi, tudo bem? \nSegue a fatura do mês. \nObrigado. \nAlguma problema na casa? Se precisar de algum coisa, é só dar um alô.")
            addFlags(Intent.FLAG_GRANT_READ_URI_PERMISSION)
        }
        try { context.startActivity(intent) }
        catch (e: Exception) { context.startActivity(Intent.createChooser(intent, "Enviar PDF via")) }
    } catch (e: Exception) { Toast.makeText(context, "Erro ao enviar via WhatsApp", Toast.LENGTH_SHORT).show() }
}

private fun mesAtualFormatado(): String = SimpleDateFormat("MMMM, yyyy", Locale("pt", "BR")).format(Date()).replaceFirstChar { it.uppercase() }
private fun normalizarMesReferencia(mes: String): String = mes.trim().replaceFirstChar { it.uppercase() }

fun gerarPdfFinanceiroMensal(
    context: Context,
    tituloResidencial: String,
    mesReferencia: String,
    receitasFaturas: List<FaturaFechada>,
    despesasMes: List<Despesa>,
    caucoesNoMes: Double = 0.0,
    residencialId: String = RESIDENCIAL_LARA
): File? {
    return try {
        val pasta = File(context.filesDir, "documentos_pdf").apply { mkdirs() }
        val mesLimpo = mesReferencia.replace(Regex("[^a-zA-Z0-9_-]"), "_")
        val resLimpo = tituloResidencial.replace(Regex("[^a-zA-Z0-9_-]"), "_")
        val arq = File(pasta, "Financeiro_${resLimpo}_${mesLimpo}.pdf")
        val totalAluguelFaturas = receitasFaturas.sumOf { it.totalAluguel }
        val totalAluguelExibido = totalAluguelFaturas + caucoesNoMes
        val totalEnergia = receitasFaturas.sumOf { it.totalEnergia }
        val totalAgua = receitasFaturas.sumOf { it.totalAgua }
        val totalReceitas = totalAluguelExibido + totalEnergia + totalAgua
        val totalDespesas = despesasMes.sumOf { it.valor }
        val saldo = totalReceitas - totalDespesas
        val pdf = PdfDocument()
        val pageInfo = PdfDocument.PageInfo.Builder(595, 842, 1).create()
        val page = pdf.startPage(pageInfo)
        val canvas = page.canvas
        val pTitulo = Paint().apply { color = Color.parseColor("#1B3B2B"); textSize = 15f; isFakeBoldText = true; isAntiAlias = true }
        val pSub = Paint().apply { color = Color.parseColor("#4A6356"); textSize = 11f; isFakeBoldText = true; isAntiAlias = true }
        val pSecao = Paint().apply { color = Color.parseColor("#2B3A32"); textSize = 11.5f; isFakeBoldText = true; isAntiAlias = true }
        val pTexto = Paint().apply { color = Color.parseColor("#1A1A1A"); textSize = 10f; isAntiAlias = true }
        val pBold = Paint().apply { color = Color.parseColor("#111111"); textSize = 10f; isFakeBoldText = true; isAntiAlias = true }
        val pLinha = Paint().apply { color = Color.parseColor("#4A8562"); strokeWidth = 1.2f; isAntiAlias = true }
        val left = 44f; val right = 551f; val larg = right - left
        var y = 36f

        val bmpLogo = carregarBitmapDrawable(context, "logo_residencial", residencialId)
        val alturaLogo = 72f
        if (bmpLogo != null && bmpLogo.width > 0) {
            val rectLogo = RectF(left, y, right, y + alturaLogo)
            val cor = bmpLogo.getPixel(bmpLogo.width / 2, 1)
            val pBg = Paint().apply { color = cor; style = Paint.Style.FILL; isAntiAlias = true }
            canvas.drawRoundRect(rectLogo, 4f, 4f, pBg)
            val esc = minOf(larg / bmpLogo.width, alturaLogo / bmpLogo.height)
            val w = bmpLogo.width * esc; val h = bmpLogo.height * esc
            val l = left + (larg - w) / 2f; val t = y + (alturaLogo - h) / 2f
            canvas.drawBitmap(bmpLogo, null, RectF(l, t, l + w, t + h), Paint(Paint.FILTER_BITMAP_FLAG or Paint.ANTI_ALIAS_FLAG))
            y += alturaLogo + 14f
        }

        canvas.drawText("RELATÓRIO FINANCEIRO MENSAL", left, y, pTitulo); y += 18f
        canvas.drawText("$tituloResidencial • Referência: $mesReferencia", left, y, pSub); y += 14f
        canvas.drawText("Atualizado em: ${dataHojeFormatada()}", left, y, pTexto); y += 8f
        canvas.drawLine(left, y, right, y, pLinha); y += 20f
        canvas.drawText("RECEITAS (FATURAS PAGAS E CAUÇÕES)", left, y, pSecao); y += 16f
        canvas.drawText("Aluguéis: ${formatarMoeda(totalAluguelExibido)}", left, y, pTexto); y += 15f
        canvas.drawText("Energia: ${formatarMoeda(totalEnergia)}", left, y, pTexto); y += 15f
        canvas.drawText("Água: ${formatarMoeda(totalAgua)}", left, y, pTexto); y += 16f
        canvas.drawText("Total de Receitas: ${formatarMoeda(totalReceitas)}", left, y, pBold); y += 24f
        canvas.drawText("DESPESAS DO MÊS", left, y, pSecao); y += 16f
        if (despesasMes.isEmpty()) { canvas.drawText("Nenhuma despesa lançada neste mês.", left, y, pTexto); y += 16f }
        else {
            for (d in despesasMes) {
                if (y > 760f) break
                val destTxt = if (d.destino.isNotBlank()) " [${d.destino}]" else ""
                canvas.drawText("${d.data} - ${d.descricao}$destTxt", left, y, pTexto)
                canvas.drawText(formatarMoeda(d.valor), right - 90f, y, pTexto)
                y += 15f
            }
        }
        y += 6f; canvas.drawText("Total de Despesas: ${formatarMoeda(totalDespesas)}", left, y, pBold); y += 24f
        canvas.drawLine(left, y, right, y, pLinha); y += 18f
        canvas.drawText("SALDO DO MÊS: ${formatarMoeda(saldo)}", left, y, pTitulo)
        pdf.finishPage(page); FileOutputStream(arq).use { pdf.writeTo(it) }; pdf.close(); arq
    } catch (e: Exception) { e.printStackTrace(); null }
}

@Composable
fun DialogFinanceiro(
    tituloResidencial: String,
    residencialId: String = RESIDENCIAL_LARA,
    faturas: List<FaturaFechada>,
    despesas: List<Despesa>,
    unidadesResidencial: List<UnidadeResidencial> = emptyList(),
    encerradosResidencial: List<ContratoEncerradoRegistro> = emptyList(),
    onDismiss: () -> Unit,
    onNovaDespesaClick: (String) -> Unit,
    onEditarDespesaClick: (Despesa) -> Unit
) {
    val context = LocalContext.current
    val mesAtual = remember { mesAtualFormatado() }
    var mesSelecionado by remember(faturas, despesas) { mutableStateOf(mesAtual) }
    val mesesDisponiveis = remember(faturas, despesas, mesAtual, unidadesResidencial, encerradosResidencial) {
        val conjunto = linkedSetOf(mesAtual)
        faturas.filter { it.pago }.map { normalizarMesReferencia(it.referencia) }.filter { it.isNotBlank() }.forEach { conjunto.add(it) }
        despesas.map { normalizarMesReferencia(it.mesReferencia) }.filter { it.isNotBlank() }.forEach { conjunto.add(it) }
        (unidadesResidencial + encerradosResidencial.map { it.unidade }).forEach { u ->
            if (u.valorCaucao > 0.0) {
                val dataBase = u.dataPagamentoCaucao.ifBlank { u.inicioContrato }
                val m = mesReferenciaDaData(dataBase, "")
                if (m.isNotBlank()) conjunto.add(normalizarMesReferencia(m))
            }
        }
        conjunto.toList()
    }
    val caucoesNoMes = remember(unidadesResidencial, encerradosResidencial, mesSelecionado) {
        calcularCaucoesNoMes(unidadesResidencial, encerradosResidencial, mesSelecionado)
    }
    val receitasMes = remember(faturas, mesSelecionado) {
        faturas.filter { it.pago && normalizarMesReferencia(it.referencia).equals(normalizarMesReferencia(mesSelecionado), ignoreCase = true) }
    }
    val despesasMes = remember(despesas, mesSelecionado) {
        despesas.filter { normalizarMesReferencia(it.mesReferencia).equals(normalizarMesReferencia(mesSelecionado), ignoreCase = true) }
    }
    val totalAluguel = receitasMes.sumOf { it.totalAluguel } + caucoesNoMes
    val totalEnergia = receitasMes.sumOf { it.totalEnergia }
    val totalAgua = receitasMes.sumOf { it.totalAgua }
    val totalReceitaMes = totalAluguel + totalEnergia + totalAgua
    val totalDespesasMes = despesasMes.sumOf { it.valor }
    val saldo = totalReceitaMes - totalDespesasMes
    var pdfMensal by remember { mutableStateOf<File?>(null) }
    LaunchedEffect(tituloResidencial, residencialId, mesSelecionado, receitasMes, despesasMes, caucoesNoMes) {
        val gerada = withContext(Dispatchers.IO) {
            gerarPdfFinanceiroMensal(context, tituloResidencial, mesSelecionado, receitasMes, despesasMes, caucoesNoMes, residencialId)
        }
        pdfMensal = gerada
    }
    AlertDialog(
        onDismissRequest = onDismiss,
        title = { Text("💲 Resumo Financeiro", fontWeight = FontWeight.Bold) },
        text = {
            Column(
                Modifier.fillMaxWidth().heightIn(max = 520.dp).verticalScroll(rememberScrollState()),
                verticalArrangement = Arrangement.spacedBy(10.dp)
            ) {
                Text("Mês de referência:", style = MaterialTheme.typography.labelLarge, fontWeight = FontWeight.SemiBold)
                Row(
                    modifier = Modifier.fillMaxWidth().horizontalScroll(rememberScrollState()),
                    horizontalArrangement = Arrangement.spacedBy(6.dp)
                ) {
                    mesesDisponiveis.forEach { mes ->
                        val selecionado = normalizarMesReferencia(mes).equals(normalizarMesReferencia(mesSelecionado), ignoreCase = true)
                        FilterChip(
                            selected = selecionado,
                            onClick = { mesSelecionado = mes },
                            label = { Text(mes, maxLines = 1) }
                        )
                    }
                }
                ElevatedCard(modifier = Modifier.fillMaxWidth()) {
                    Column(Modifier.padding(12.dp), verticalArrangement = Arrangement.spacedBy(4.dp)) {
                        Text("Receitas • $mesSelecionado", fontWeight = FontWeight.Bold, color = MaterialTheme.colorScheme.primary)
                        if (receitasMes.isEmpty() && caucoesNoMes == 0.0) {
                            Text("Nenhuma fatura paga neste mês.", style = MaterialTheme.typography.bodySmall)
                        } else {
                            Row(Modifier.fillMaxWidth(), horizontalArrangement = Arrangement.SpaceBetween) { Text("Aluguéis"); Text(formatarMoeda(totalAluguel), fontWeight = FontWeight.SemiBold) }
                            Row(Modifier.fillMaxWidth(), horizontalArrangement = Arrangement.SpaceBetween) { Text("Energia"); Text(formatarMoeda(totalEnergia), fontWeight = FontWeight.SemiBold) }
                            Row(Modifier.fillMaxWidth(), horizontalArrangement = Arrangement.SpaceBetween) { Text("Água"); Text(formatarMoeda(totalAgua), fontWeight = FontWeight.SemiBold) }
                        }
                        HorizontalDivider(Modifier.padding(vertical = 4.dp))
                        Row(Modifier.fillMaxWidth(), horizontalArrangement = Arrangement.SpaceBetween) {
                            Text("Total Receitas", fontWeight = FontWeight.Bold)
                            Text(formatarMoeda(totalReceitaMes), fontWeight = FontWeight.Bold, color = MaterialTheme.colorScheme.primary)
                        }
                        Spacer(Modifier.height(8.dp))
                        Text("Despesas • $mesSelecionado", fontWeight = FontWeight.Bold, color = MaterialTheme.colorScheme.error)
                        if (despesasMes.isEmpty()) {
                            Text("Nenhuma despesa lançada neste mês.", style = MaterialTheme.typography.bodySmall)
                        } else {
                            despesasMes.forEach { d ->
                                val destTag = if (d.destino.isNotBlank()) " [${d.destino}]" else ""
                                Row(Modifier.fillMaxWidth().clickable { onEditarDespesaClick(d) }, horizontalArrangement = Arrangement.SpaceBetween, verticalAlignment = Alignment.CenterVertically) {
                                    Text("${d.data} - ${d.descricao}$destTag", style = MaterialTheme.typography.bodySmall, modifier = Modifier.weight(1f))
                                    Text(formatarMoeda(d.valor), style = MaterialTheme.typography.bodySmall, color = MaterialTheme.colorScheme.error)
                                    Text("✏️", modifier = Modifier.padding(start = 4.dp))
                                }
                            }
                        }
                        Row(Modifier.fillMaxWidth(), horizontalArrangement = Arrangement.SpaceBetween) {
                            Text("Total Despesas", fontWeight = FontWeight.Bold)
                            Text(formatarMoeda(totalDespesasMes), fontWeight = FontWeight.Bold, color = MaterialTheme.colorScheme.error)
                        }
                        Spacer(Modifier.height(6.dp))
                        OutlinedButton(onClick = { onNovaDespesaClick(mesSelecionado) }, modifier = Modifier.fillMaxWidth()) {
                            Text("+ Nova Despesa")
                        }
                        if (despesasMes.isNotEmpty()) {
                            OutlinedButton(onClick = {
                                despesasMes.firstOrNull()?.let { onEditarDespesaClick(it) }
                            }, modifier = Modifier.fillMaxWidth()) {
                                Text("✏️ Editar Despesas")
                            }
                        }
                        HorizontalDivider(Modifier.padding(vertical = 6.dp))
                        Row(Modifier.fillMaxWidth(), horizontalArrangement = Arrangement.SpaceBetween) {
                            Text("Saldo do Mês", fontWeight = FontWeight.Bold, style = MaterialTheme.typography.titleMedium)
                            Text(
                                formatarMoeda(saldo),
                                fontWeight = FontWeight.Bold,
                                style = MaterialTheme.typography.titleMedium,
                                color = if (saldo >= 0) MaterialTheme.colorScheme.primary else MaterialTheme.colorScheme.error
                            )
                        }
                    }
                }
                OutlinedCard(modifier = Modifier.fillMaxWidth()) {
                    Column(Modifier.padding(10.dp), verticalArrangement = Arrangement.spacedBy(6.dp)) {
                        Text(
                            text = pdfMensal?.let { "PDF mensal atualizado: ${it.name}" } ?: "Atualizando PDF mensal...",
                            style = MaterialTheme.typography.labelSmall,
                            color = MaterialTheme.colorScheme.secondary
                        )
                        Row(Modifier.fillMaxWidth(), horizontalArrangement = Arrangement.spacedBy(8.dp)) {
                            OutlinedButton(
                                onClick = {
                                    val arq = pdfMensal ?: gerarPdfFinanceiroMensal(context, tituloResidencial, mesSelecionado, receitasMes, despesasMes, caucoesNoMes, residencialId)
                                    if (arq != null && arq.exists()) abrirPdfComFileProvider(context, arq.absolutePath, "Abrir PDF Mensal")
                                    else Toast.makeText(context, "PDF mensal indisponível.", Toast.LENGTH_SHORT).show()
                                },
                                modifier = Modifier.weight(1f)
                            ) {
                                Text("Abrir PDF", style = MaterialTheme.typography.labelMedium)
                            }
                            OutlinedButton(
                                onClick = {
                                    val arq = pdfMensal ?: gerarPdfFinanceiroMensal(context, tituloResidencial, mesSelecionado, receitasMes, despesasMes, caucoesNoMes, residencialId)
                                    if (arq != null && arq.exists()) compartilharPdfComFileProvider(context, arq)
                                    else Toast.makeText(context, "PDF mensal indisponível.", Toast.LENGTH_SHORT).show()
                                },
                                modifier = Modifier.weight(1f)
                            ) {
                                Text("Compartilhar", style = MaterialTheme.typography.labelMedium)
                            }
                        }
                    }
                }
            }
        },
        confirmButton = { TextButton(onClick = onDismiss) { Text("Fechar") } }
    )
}

@Composable
fun DialogConfiguracoesGlobais(unidades: List<UnidadeResidencial>, onDismiss: () -> Unit, onSalvarConfiguracoes: (String, String, String, String, String) -> Unit) {
    val context = LocalContext.current
    val prefs = context.getSharedPreferences(PREFS_NAME, Context.MODE_PRIVATE)
    val residencialId = prefs.getString(PREF_RESIDENCIAL_ATIVO, "").orEmpty()
    val nomeResidencial = nomeResidencialPara(context, residencialId)
    val dadosLocador = if (residencialId.isBlank()) obterDadosLocadorPadrao(residencialId) else carregarDadosLocador(context, residencialId)
    val configSalva = if (residencialId.isBlank()) null else carregarConfigContratos(context, residencialId)

    var nome by remember(residencialId) { mutableStateOf(dadosLocador.nomeLocador.ifBlank { obterNomeLocador(context, residencialId) }) }
    var cpf by remember(residencialId) { mutableStateOf(dadosLocador.cpfLocador.ifBlank { obterCpfLocador(context, residencialId) }) }
    var pix by remember(residencialId) { mutableStateOf(configSalva?.first ?: unidades.firstOrNull()?.chavePix.orEmpty()) }
    var agua by remember(residencialId) { mutableStateOf(formatarNumeroSemVirgulaPonto(configSalva?.second ?: unidades.firstOrNull()?.valorAgua ?: 35.0)) }
    var energia by remember(residencialId) { mutableStateOf(formatarNumeroSemVirgulaPonto(configSalva?.third ?: unidades.firstOrNull()?.tarifaEnergia ?: 1.21)) }

    AlertDialog(
        onDismissRequest = onDismiss,
        title = { Text("⚙️ Configurações dos Contratos", fontWeight = FontWeight.Bold) },
        text = {
            Column(Modifier.fillMaxWidth().heightIn(max = 500.dp).verticalScroll(rememberScrollState()), verticalArrangement = Arrangement.spacedBy(10.dp)) {
                Text("Residencial: $nomeResidencial", fontWeight = FontWeight.SemiBold, color = MaterialTheme.colorScheme.primary)
                Text("Dados do Locador deste Residencial", fontWeight = FontWeight.Bold)
                OutlinedTextField(nome, { nome = it }, label = { Text("Nome do Locador") }, modifier = Modifier.fillMaxWidth())
                OutlinedTextField(cpf, { cpf = it }, label = { Text("CPF do Locador") }, modifier = Modifier.fillMaxWidth())
                HorizontalDivider(Modifier.padding(vertical = 8.dp))
                Text("Valores Padrões deste Residencial", fontWeight = FontWeight.Bold)
                OutlinedTextField(pix, { pix = it }, label = { Text("Chave PIX") }, modifier = Modifier.fillMaxWidth())
                OutlinedTextField(agua, { agua = it }, label = { Text("Valor Padrão da Água (R$)") }, keyboardOptions = KeyboardOptions(keyboardType = KeyboardType.Decimal), modifier = Modifier.fillMaxWidth())
                OutlinedTextField(energia, { energia = it }, label = { Text("Tarifa Padrão da Energia (R$/kWh)") }, keyboardOptions = KeyboardOptions(keyboardType = KeyboardType.Decimal), modifier = Modifier.fillMaxWidth())
                Text(
                    "Atenção: aplicado somente aos contratos ativos de $nomeResidencial. Os demais residenciais não serão alterados.",
                    style = MaterialTheme.typography.labelSmall,
                    color = MaterialTheme.colorScheme.error
                )
            }
        },
        confirmButton = {
            Button({ onSalvarConfiguracoes(pix.trim(), nome.trim(), cpf.trim(), agua, energia); onDismiss() }) {
                Text("Aplicar ao Residencial")
            }
        },
        dismissButton = { TextButton(onDismiss) { Text("Cancelar") } }
    )
}

@Composable
fun DialogContratosEncerradosAgrupados(contratos: List<ContratoEncerradoRegistro>, onDismiss: () -> Unit) {
    val context = LocalContext.current
    AlertDialog(onDismissRequest = onDismiss, title = { Text("Contratos encerrados") }, text = {
        if (contratos.isEmpty()) Box(Modifier.fillMaxWidth().padding(24.dp), contentAlignment = Alignment.Center) { Text("Nenhum.") }
        else LazyColumn(Modifier.fillMaxWidth().heightIn(max = 460.dp), verticalArrangement = Arrangement.spacedBy(12.dp)) {
            items(contratos.size) { idx -> val r = contratos[idx]; val u = r.unidade
                ElevatedCard { Column(Modifier.padding(12.dp)) {
                    Text("${u.imovel} • ${u.locatario}", fontWeight = FontWeight.Bold); Text("Encerrado em: ${r.dataEncerramento}", style = MaterialTheme.typography.bodySmall, color = MaterialTheme.colorScheme.error)
                    if (u.caminhoContratoPdf.isNotBlank() && File(u.caminhoContratoPdf).exists()) Row(Modifier.fillMaxWidth(), horizontalArrangement = Arrangement.End) { TextButton({ abrirPdfComFileProvider(context, u.caminhoContratoPdf, "Visualizar") }) { Text("Visualizar") }; TextButton({ baixarContratoParaDownloads(context, u) }) { Text("Baixar") } }
                    HorizontalDivider(Modifier.padding(vertical = 8.dp)); Text("Documentos (${r.documentos.size}):", fontWeight = FontWeight.Bold)
                    r.documentos.forEach { d -> OutlinedCard(Modifier.fillMaxWidth().padding(top = 4.dp)) { Column(Modifier.padding(10.dp)) { Text("${d.tipo} • ${d.referencia}"); if (File(d.caminhoPdf).exists()) Row(Modifier.fillMaxWidth(), horizontalArrangement = Arrangement.End) { TextButton({ abrirPdfComFileProvider(context, d.caminhoPdf, "Abrir") }) { Text("Abrir") }; TextButton({ compartilharPdfComFileProvider(context, File(d.caminhoPdf)) }) { Text("Enviar") } } } } }
                } }
            }
        }
    }, confirmButton = { TextButton(onDismiss) { Text("Fechar") } })
}

@Composable
fun DialogHistoricoDocumentos(titulo: String, subtitulo: String, itens: List<DocumentoHistorico>, vazioMensagem: String, onExcluir: (DocumentoHistorico) -> Unit, onDismiss: () -> Unit) {
    val context = LocalContext.current
    val itensOrdenados = remember(itens) { itens.sortedByDescending { it.timestamp } }
    AlertDialog(onDismissRequest = onDismiss, title = { Text(titulo) }, text = {
        Column(verticalArrangement = Arrangement.spacedBy(8.dp)) {
            Text(subtitulo, style = MaterialTheme.typography.labelSmall, color = MaterialTheme.colorScheme.onSurfaceVariant)
            if (itensOrdenados.isEmpty()) Box(Modifier.fillMaxWidth().padding(24.dp), contentAlignment = Alignment.Center) { Text(vazioMensagem) }
            else LazyColumn(Modifier.fillMaxWidth().heightIn(max = 400.dp), verticalArrangement = Arrangement.spacedBy(8.dp)) {
                items(itensOrdenados, key = { it.id }) { i ->
                    OutlinedCard { Column(Modifier.padding(12.dp)) {
                        Row(Modifier.fillMaxWidth(), horizontalArrangement = Arrangement.SpaceBetween) { Text("${i.tipo} • ${i.imovel}", fontWeight = FontWeight.Bold); Text(formatarMoeda(i.valorTotal), fontWeight = FontWeight.Bold, color = MaterialTheme.colorScheme.primary) }
                        Text("Locatário: ${i.locatario} • Ref.: ${i.referencia}", style = MaterialTheme.typography.bodySmall)
                        if (File(i.caminhoPdf).exists()) Row(Modifier.fillMaxWidth(), horizontalArrangement = Arrangement.SpaceBetween) { TextButton({ onExcluir(i) }) { Text("Excluir", color = MaterialTheme.colorScheme.error) }; Row { TextButton({ abrirPdfComFileProvider(context, i.caminhoPdf, "Abrir") }) { Text("Abrir") }; TextButton({ compartilharPdfComFileProvider(context, File(i.caminhoPdf)) }) { Text("Enviar") } } }
                    } }
                }
            }
        }
    }, confirmButton = { TextButton(onDismiss) { Text("Fechar") } })
}

@Composable
fun CartaoUnidade(
    unidade: UnidadeResidencial,
    faturaFechada: FaturaFechada?,
    estiloCartao: String,
    temReciboGerado: Boolean,
    temComprovante: Boolean,
    caminhoComprovante: String,
    onMostrarRecibo: () -> Unit,
    onMostrarComprovante: () -> Unit,
    onCompartilharComprovante: () -> Unit,
    onEditar: () -> Unit,
    onMostrarDetalhes: () -> Unit,
    onMostrarContato: () -> Unit,
    onMostrarHistoricoPagamentos: () -> Unit,
    onGerarFatura: () -> Unit,
    onGerarRecibo: () -> Unit,
    onMostrarFatura: () -> Unit,
    onCompartilharFatura: () -> Unit,
    onEnviarFaturaWhatsApp: () -> Unit,
    onCompartilharRecibo: () -> Unit,
    onEnviarReciboWhatsApp: () -> Unit,
    onMarcarPago: () -> Unit,
    onAnexarComprovante: () -> Unit,
    onVisualizarContrato: () -> Unit,
    onBaixarContrato: () -> Unit,
    onExcluir: () -> Unit
) {
    val context = LocalContext.current
    val p = obterPaletaCartao(estiloCartao)
    val dataLeitura = remember(unidade.dataLeituraManual, unidade.vencimentoTexto) { calcularDataLeituraEnergia(unidade.dataLeituraManual, unidade.vencimentoTexto) }
    val dataVencimentoStr = remember(unidade.vencimentoTexto) { calcularDataVencimentoInquilino(unidade.vencimentoTexto) }
    var menuAberto by remember { mutableStateOf(false) }
    var menuFaturaAberto by remember { mutableStateOf(false) }
    var menuReciboAberto by remember { mutableStateOf(false) }
    var menuComprovanteAberto by remember { mutableStateOf(false) }
    val sdf = remember { SimpleDateFormat("dd/MM/yyyy", Locale("pt", "BR")) }
    val dataVenc = remember(dataVencimentoStr) { try { sdf.parse(dataVencimentoStr) } catch (_: Exception) { null } }
    val hoje = remember { Date() }
    val isAtrasado = faturaFechada != null && !faturaFechada.pago && dataVenc != null && hoje.after(dataVenc)
    val exibirFatura = faturaFechada != null

    Card(
        modifier = Modifier.fillMaxWidth().border(2.dp, p.corBorda, p.formato),
        shape = p.formato,
        colors = CardDefaults.cardColors(containerColor = p.fundoCartao),
        elevation = CardDefaults.cardElevation(defaultElevation = p.elevacao)
    ) {
        Column(Modifier.padding(p.paddingInterno)) {
            Row(Modifier.fillMaxWidth(), horizontalArrangement = Arrangement.SpaceBetween, verticalAlignment = Alignment.CenterVertically) {
                Column(Modifier.weight(1f)) {
                    Text("${unidade.imovel} • ${unidade.locatario}", style = MaterialTheme.typography.titleMedium, fontWeight = FontWeight.Bold, color = p.corTitulo)
                    Text("Última leitura: ${formatarNumero(unidade.ultimaLeitura)} kWh • Venc.: ${unidade.vencimentoTexto}", style = MaterialTheme.typography.bodySmall, color = p.corSubtitulo)
                }
                Box {
                    IconButton({ menuAberto = true }, Modifier.size(36.dp)) { Text("⋮", style = MaterialTheme.typography.titleLarge, fontWeight = FontWeight.Bold, color = p.corTitulo) }
                    DropdownMenu(menuAberto, { menuAberto = false }) {
                        DropdownMenuItem({ Text("Editar") }, { menuAberto = false; onEditar() })
                        DropdownMenuItem({ Text("Contatos") }, { menuAberto = false; onMostrarContato() })
                        DropdownMenuItem({ Text("Detalhes Contrato") }, { menuAberto = false; onMostrarDetalhes() })
                        DropdownMenuItem({ Text("Histórico de Pagamentos") }, { menuAberto = false; onMostrarHistoricoPagamentos() })
                        DropdownMenuItem({ Text("Excluir", color = MaterialTheme.colorScheme.error) }, { menuAberto = false; onExcluir() })
                        HorizontalDivider()
                        DropdownMenuItem({ Text("Visualizar contrato") }, { menuAberto = false; if (unidade.caminhoContratoPdf.isNotBlank() && File(unidade.caminhoContratoPdf).exists()) onVisualizarContrato() else Toast.makeText(context, "Não disponível.", Toast.LENGTH_SHORT).show() })
                        DropdownMenuItem({ Text("Baixar Contrato") }, { menuAberto = false; if (unidade.caminhoContratoPdf.isNotBlank() && File(unidade.caminhoContratoPdf).exists()) onBaixarContrato() else Toast.makeText(context, "Não disponível.", Toast.LENGTH_SHORT).show() })
                    }
                }
            }
            if (isAtrasado) {
                Spacer(Modifier.height(6.dp))
                Surface(color = MaterialTheme.colorScheme.error, shape = MaterialTheme.shapes.small, modifier = Modifier.fillMaxWidth()) {
                    Text("⚠️ ATRASO NO ALUGUEL", Modifier.padding(8.dp), style = MaterialTheme.typography.labelMedium, fontWeight = FontWeight.Bold, color = MaterialTheme.colorScheme.onError, textAlign = TextAlign.Center)
                }
            }
            if (exibirFatura && faturaFechada != null) {
                Spacer(Modifier.height(6.dp))
                Row(Modifier.fillMaxWidth(), horizontalArrangement = Arrangement.spacedBy(8.dp), verticalAlignment = Alignment.CenterVertically) {
                    Surface(color = if (faturaFechada.pago) ComposeColor(0xFF2E7D32) else p.corCardInterno, shape = MaterialTheme.shapes.small, modifier = Modifier.weight(1f)) {
                        Text("Fatura: ${faturaFechada.referencia} • ${formatarMoeda(faturaFechada.valorTotal)}", Modifier.padding(10.dp, 5.dp), style = MaterialTheme.typography.bodySmall, fontWeight = FontWeight.SemiBold, color = if (faturaFechada.pago) ComposeColor.White else p.corTextoInterno)
                    }
                    if (faturaFechada.pago) {
                        Surface(color = ComposeColor(0xFF2E7D32), shape = MaterialTheme.shapes.small) {
                            Text("✓ PAGO", Modifier.padding(10.dp, 5.dp), style = MaterialTheme.typography.labelMedium, fontWeight = FontWeight.Bold, color = ComposeColor.White)
                        }
                        Box {
                            OutlinedButton(onClick = { menuComprovanteAberto = true }, contentPadding = PaddingValues(8.dp, 4.dp)) { Text("Comprovante ▾", style = MaterialTheme.typography.labelSmall) }
                            DropdownMenu(expanded = menuComprovanteAberto, onDismissRequest = { menuComprovanteAberto = false }) {
                                DropdownMenuItem(text = { Text(if (temComprovante) "Substituir comprovante" else "Anexar comprovante") }, onClick = { menuComprovanteAberto = false; onAnexarComprovante() })
                                DropdownMenuItem(text = { Text("Visualizar comprovante") }, onClick = { menuComprovanteAberto = false; if (temComprovante) onMostrarComprovante() else Toast.makeText(context, "Nenhum comprovante anexado.", Toast.LENGTH_SHORT).show() })
                                DropdownMenuItem(text = { Text("Compartilhar comprovante") }, onClick = { menuComprovanteAberto = false; if (temComprovante) onCompartilharComprovante() else Toast.makeText(context, "Nenhum comprovante anexado.", Toast.LENGTH_SHORT).show() })
                            }
                        }
                    } else {
                        OutlinedButton(onMarcarPago, contentPadding = PaddingValues(10.dp, 4.dp)) {
                            Text("Marcar Pago", style = MaterialTheme.typography.labelMedium, fontWeight = FontWeight.Bold)
                        }
                    }
                }
            }
            HorizontalDivider(Modifier.padding(vertical = 6.dp), color = p.corDivisor)
            Row(Modifier.fillMaxWidth(), horizontalArrangement = Arrangement.SpaceBetween) {
                Text("Início: ${unidade.inicioContrato}", style = MaterialTheme.typography.bodySmall, color = p.corInicio)
                Text("Fim: ${unidade.vencimentoContrato}", style = MaterialTheme.typography.bodySmall, fontWeight = FontWeight.Bold, color = p.corFim)
            }
            Spacer(Modifier.height(6.dp))
            Card(modifier = Modifier.fillMaxWidth(), shape = RoundedCornerShape(8.dp), colors = CardDefaults.cardColors(containerColor = p.corCardInterno)) {
                Column(Modifier.fillMaxWidth().padding(12.dp, 8.dp), verticalArrangement = Arrangement.spacedBy(4.dp)) {
                    Row(Modifier.fillMaxWidth(), horizontalArrangement = Arrangement.SpaceBetween) {
                        Text("Data de leitura da energia", style = MaterialTheme.typography.labelLarge, fontWeight = FontWeight.SemiBold, color = p.corTextoInterno)
                        Text(dataLeitura, style = MaterialTheme.typography.titleMedium, fontWeight = FontWeight.Bold, color = p.corTitulo)
                    }
                    Row(Modifier.fillMaxWidth(), horizontalArrangement = Arrangement.SpaceBetween) {
                        Text("Vencimento do inquilino", style = MaterialTheme.typography.labelLarge, fontWeight = FontWeight.SemiBold, color = p.corTextoInterno)
                        Text(dataVencimentoStr, style = MaterialTheme.typography.titleMedium, fontWeight = FontWeight.Bold, color = p.corTitulo)
                    }
                }
            }
            Spacer(Modifier.height(8.dp))
            Row(Modifier.fillMaxWidth(), horizontalArrangement = Arrangement.spacedBy(4.dp)) {
                Box(Modifier.weight(1f)) {
                    Button(onClick = { menuFaturaAberto = true }, modifier = Modifier.fillMaxWidth(), contentPadding = PaddingValues(4.dp, 8.dp), colors = ButtonDefaults.buttonColors(containerColor = p.corBotaoFatura, contentColor = p.corTextoBotaoFatura)) {
                        Text("Fatura ▾", style = MaterialTheme.typography.labelMedium, textAlign = TextAlign.Center)
                    }
                    DropdownMenu(expanded = menuFaturaAberto, onDismissRequest = { menuFaturaAberto = false }) {
                        if (faturaFechada == null) {
                            DropdownMenuItem(text = { Text("Emitir fatura") }, onClick = { menuFaturaAberto = false; onGerarFatura() })
                        } else if (!faturaFechada.pago) {
                            DropdownMenuItem(text = { Text("✅ Marcar como Pago", color = ComposeColor(0xFF2E7D32), fontWeight = FontWeight.Bold) }, onClick = { menuFaturaAberto = false; onMarcarPago() })
                            HorizontalDivider()
                            DropdownMenuItem(text = { Text("Alterar fatura") }, onClick = { menuFaturaAberto = false; onGerarFatura() })
                            DropdownMenuItem(text = { Text("Visualizar fatura") }, onClick = { menuFaturaAberto = false; onMostrarFatura() })
                            DropdownMenuItem(text = { Text("Compartilhar fatura") }, onClick = { menuFaturaAberto = false; onCompartilharFatura() })
                            DropdownMenuItem(text = { Text("📲 Enviar no WhatsApp") }, onClick = { menuFaturaAberto = false; onEnviarFaturaWhatsApp() })
                        } else {
                            DropdownMenuItem(text = { Text("Alterar fatura") }, onClick = { menuFaturaAberto = false; onGerarFatura() })
                            DropdownMenuItem(text = { Text("Visualizar fatura") }, onClick = { menuFaturaAberto = false; onMostrarFatura() })
                            DropdownMenuItem(text = { Text("Compartilhar fatura") }, onClick = { menuFaturaAberto = false; onCompartilharFatura() })
                            DropdownMenuItem(text = { Text("📲 Enviar no WhatsApp") }, onClick = { menuFaturaAberto = false; onEnviarFaturaWhatsApp() })
                        }
                    }
                }
                Box(Modifier.weight(1f)) {
                    FilledTonalButton(onClick = { menuReciboAberto = true }, modifier = Modifier.fillMaxWidth(), contentPadding = PaddingValues(4.dp, 8.dp), colors = ButtonDefaults.filledTonalButtonColors(containerColor = p.corBotaoRecibo.copy(alpha = 0.85f), contentColor = p.corTextoBotaoRecibo)) {
                        Text("Recibo ▾", style = MaterialTheme.typography.labelMedium, textAlign = TextAlign.Center)
                    }
                    DropdownMenu(expanded = menuReciboAberto, onDismissRequest = { menuReciboAberto = false }) {
                        if (!temReciboGerado) {
                            DropdownMenuItem(text = { Text("Gerar recibo") }, onClick = { menuReciboAberto = false; onGerarRecibo() })
                        } else {
                            DropdownMenuItem(text = { Text("Visualizar recibo") }, onClick = { menuReciboAberto = false; onMostrarRecibo() })
                            DropdownMenuItem(text = { Text("Compartilhar recibo") }, onClick = { menuReciboAberto = false; onCompartilharRecibo() })
                            DropdownMenuItem(text = { Text("📲 Enviar no WhatsApp") }, onClick = { menuReciboAberto = false; onEnviarReciboWhatsApp() })
                        }
                    }
                }
            }
        }
    }
}

@Composable
fun DialogFormularioUnidade(
    unidadeInicial: UnidadeResidencial?,
    residencialAtivo: String,
    onDismiss: () -> Unit,
    onEncerrarContrato: (() -> Unit)?,
    onContratoFotosGerado: (String, String, String, String, String, String) -> Unit = { _, _, _, _, _, _ -> },
    onSalvar: (UnidadeResidencial, Boolean) -> Unit
) {
    val context = LocalContext.current
    val idUnidade = remember { unidadeInicial?.id ?: UUID.randomUUID().toString() }
    val condominioNome = if (residencialAtivo == RESIDENCIAL_LIMA) "RESIDENCIAL LIMA" else "RESIDENCIAL LARA ALVES"
    var imovel by remember { mutableStateOf(unidadeInicial?.imovel ?: "") }
    var locatario by remember { mutableStateOf(unidadeInicial?.locatario ?: "") }
    var cpf by remember { mutableStateOf(unidadeInicial?.cpf ?: "") }
    var contato by remember { mutableStateOf(unidadeInicial?.contato ?: "") }
    var chavePix by remember { mutableStateOf(unidadeInicial?.chavePix ?: "") }
    var vencimentoTexto by remember { mutableStateOf(unidadeInicial?.vencimentoTexto ?: "Dia 02") }
    var aluguel by remember { mutableStateOf(formatarNumeroSemVirgulaPonto(unidadeInicial?.valorAluguel ?: 500.0)) }
    var agua by remember { mutableStateOf(formatarNumeroSemVirgulaPonto(unidadeInicial?.valorAgua ?: 35.0)) }
    var tarifaEnergia by remember { mutableStateOf(formatarNumeroSemVirgulaPonto(unidadeInicial?.tarifaEnergia ?: 1.21)) }
    var energiaFixa by remember { mutableStateOf(unidadeInicial?.energiaFixa ?: false) }
    var leituraInicial by remember { mutableStateOf(formatarNumeroSemVirgulaPonto(unidadeInicial?.ultimaLeitura ?: 0.0)) }
    var inicioContrato by remember { mutableStateOf(if (unidadeInicial?.inicioContrato == "Não informado") "" else (unidadeInicial?.inicioContrato ?: "")) }
    var vencimentoContrato by remember { mutableStateOf(if (unidadeInicial?.vencimentoContrato == "Não informado") "" else (unidadeInicial?.vencimentoContrato ?: "")) }
    var dataLimiteMoradia by remember { mutableStateOf(unidadeInicial?.dataLimiteMoradia ?: "") }
    var valorCaucao by remember { mutableStateOf(if ((unidadeInicial?.valorCaucao ?: 0.0) > 0.0) formatarNumeroSemVirgulaPonto(unidadeInicial!!.valorCaucao) else "") }
    var gerarReciboCaucao by remember { mutableStateOf(false) }
    var dataPagamentoCaucao by remember { mutableStateOf(unidadeInicial?.dataPagamentoCaucao ?: "") }
    var nomePdf by remember { mutableStateOf(unidadeInicial?.nomeArquivoContrato ?: "") }
    var caminhoPdf by remember { mutableStateOf(unidadeInicial?.caminhoContratoPdf ?: "") }
    var definirDataLeituraManual by remember { mutableStateOf(unidadeInicial?.dataLeituraManual?.isNotBlank() == true) }
    var dataLeituraManual by remember { mutableStateOf(unidadeInicial?.dataLeituraManual ?: "") }
    val leituraEnergiaPreview = remember(dataLeituraManual, definirDataLeituraManual, vencimentoTexto) { if (definirDataLeituraManual && dataLeituraManual.isNotBlank()) dataLeituraManual else calcularDataLeituraEnergia("", vencimentoTexto) }
    val vencimentoInquilinoPreview = remember(vencimentoTexto) { calcularDataVencimentoInquilino(vencimentoTexto) }
    val launcherPdf = rememberLauncherForActivityResult(ActivityResultContracts.OpenDocument()) { uri ->
        if (uri != null) { val salvo = salvarPdfContrato(context, idUnidade, uri); if (salvo != null) { nomePdf = salvo.first; caminhoPdf = salvo.second; Toast.makeText(context, "PDF anexado!", Toast.LENGTH_SHORT).show() } }
    }
    val launcherFotosPdf = rememberLauncherForActivityResult(ActivityResultContracts.GetMultipleContents()) { uris ->
        if (uris.isNotEmpty()) {
            val salvo = criarPdfDeImagens(context, idUnidade, uris)
            if (salvo != null) {
                nomePdf = salvo.first
                caminhoPdf = salvo.second
                onContratoFotosGerado(
                    idUnidade,
                    salvo.first,
                    salvo.second,
                    imovel.trim().ifBlank { unidadeInicial?.imovel ?: "Unidade" },
                    locatario.trim().ifBlank { unidadeInicial?.locatario ?: "Locatário" },
                    cpf.trim().ifBlank { unidadeInicial?.cpf ?: "Não informado" }
                )
                Toast.makeText(context, "PDF gerado e salvo no Histórico!", Toast.LENGTH_LONG).show()
            }
        }
    }
    AlertDialog(onDismissRequest = onDismiss, title = { Text(if (unidadeInicial == null) "Novo Contrato" else "Editar Contrato") }, text = {
        Column(Modifier.fillMaxWidth().heightIn(max = 460.dp).verticalScroll(rememberScrollState()), verticalArrangement = Arrangement.spacedBy(8.dp)) {
            OutlinedTextField(imovel, { imovel = it }, label = { Text("Imóvel / Unidade") }, singleLine = true)
            OutlinedTextField(locatario, { locatario = it }, label = { Text("Locatário") }, singleLine = true)
            OutlinedTextField(cpf, { cpf = it }, label = { Text("CPF") }, keyboardOptions = KeyboardOptions(keyboardType = KeyboardType.Number), singleLine = true)
            OutlinedTextField(contato, { contato = it }, label = { Text("Contato (Tel/WhatsApp)") }, keyboardOptions = KeyboardOptions(keyboardType = KeyboardType.Phone), singleLine = true)
            OutlinedTextField(vencimentoTexto, { vencimentoTexto = it }, label = { Text("Vencimento Mensal (ex: Dia 02)") }, singleLine = true)
            Row(verticalAlignment = Alignment.CenterVertically) { Checkbox(definirDataLeituraManual, { definirDataLeituraManual = it }); Text("Definir data leitura manual", style = MaterialTheme.typography.bodySmall) }
            if (definirDataLeituraManual) { OutlinedTextField(dataLeituraManual, { dataLeituraManual = it }, label = { Text("Data de Leitura Manual (DD/MM/AAAA)") }, singleLine = true) }
            else { Text("Data de leitura da energia: $leituraEnergiaPreview", style = MaterialTheme.typography.bodySmall, fontWeight = FontWeight.Bold) }
            Text("Vencimento do inquilino: $vencimentoInquilinoPreview", style = MaterialTheme.typography.bodySmall, fontWeight = FontWeight.Bold)
            OutlinedTextField(aluguel, { aluguel = it }, label = { Text("Valor Aluguel (R$)") }, keyboardOptions = KeyboardOptions(keyboardType = KeyboardType.Decimal), singleLine = true)
            OutlinedTextField(valorCaucao, { valorCaucao = it }, label = { Text("Valor do Caução (R$)") }, keyboardOptions = KeyboardOptions(keyboardType = KeyboardType.Decimal), singleLine = true)
            Row(verticalAlignment = Alignment.CenterVertically) { Checkbox(gerarReciboCaucao, { gerarReciboCaucao = it }); Text("Gerar recibo aluguel caução", style = MaterialTheme.typography.bodySmall) }
            OutlinedTextField(dataPagamentoCaucao, { dataPagamentoCaucao = it }, label = { Text("Data Pagamento Caução (DD/MM/AAAA)") }, singleLine = true)
            OutlinedTextField(agua, { agua = it }, label = { Text("Valor Água (R$)") }, keyboardOptions = KeyboardOptions(keyboardType = KeyboardType.Decimal), singleLine = true)
            Row(Modifier.fillMaxWidth(), verticalAlignment = Alignment.CenterVertically) {
                Row(Modifier.weight(1f), verticalAlignment = Alignment.CenterVertically) { Checkbox(!energiaFixa, { if (it) energiaFixa = false }); Text("Tarifa por kWh", style = MaterialTheme.typography.bodySmall) }
                Row(Modifier.weight(1f), verticalAlignment = Alignment.CenterVertically) { Checkbox(energiaFixa, { if (it) energiaFixa = true }); Text("Valor Fixo", style = MaterialTheme.typography.bodySmall) }
            }
            OutlinedTextField(tarifaEnergia, { tarifaEnergia = it }, label = { Text(if (energiaFixa) "Apenas Energia (R$)" else "Tarifa Energia por kWh (R$)") }, keyboardOptions = KeyboardOptions(keyboardType = KeyboardType.Decimal), singleLine = true)
            if (!energiaFixa) { OutlinedTextField(leituraInicial, { leituraInicial = it }, label = { Text("Leitura Atual (kWh)") }, keyboardOptions = KeyboardOptions(keyboardType = KeyboardType.Decimal), singleLine = true) }
            OutlinedTextField(inicioContrato, { inicioContrato = it }, label = { Text("Início do Contrato (DD/MM/AAAA)") }, singleLine = true)
            OutlinedTextField(vencimentoContrato, { vencimentoContrato = it }, label = { Text("Fim Contrato (DD/MM/AAAA)") }, singleLine = true)
            OutlinedTextField(dataLimiteMoradia, { dataLimiteMoradia = it }, label = { Text("Data Limite Moradia (DD/MM/AAAA)") }, singleLine = true)
            OutlinedTextField(chavePix, { chavePix = it }, label = { Text("Chave Pix") }, singleLine = true)
            OutlinedButton({ launcherPdf.launch(arrayOf("application/pdf")) }, Modifier.fillMaxWidth()) { Text(if (caminhoPdf.isNotBlank()) "Trocar PDF ($nomePdf)" else "Adicionar PDF Contrato") }
            OutlinedButton({ launcherFotosPdf.launch("image/*") }, Modifier.fillMaxWidth()) { Text("Criar PDF por Fotos") }
            if (caminhoPdf.isNotBlank() && File(caminhoPdf).exists()) {
                Row(Modifier.fillMaxWidth(), horizontalArrangement = Arrangement.spacedBy(8.dp)) {
                    TextButton({ abrirPdfComFileProvider(context, caminhoPdf, "Visualizar") }, Modifier.weight(1f)) { Text("Visualizar") }
                    TextButton({ baixarArquivoPdfParaDownloads(context, File(caminhoPdf), nomePdf.ifBlank { "Contrato.pdf" }) }, Modifier.weight(1f)) { Text("Baixar PDF") }
                }
            }
            if (unidadeInicial != null && onEncerrarContrato != null) { OutlinedButton(onEncerrarContrato, Modifier.fillMaxWidth(), colors = ButtonDefaults.outlinedButtonColors(contentColor = MaterialTheme.colorScheme.error)) { Text("Encerrar Contrato") } }
        }
    }, confirmButton = {
        Button({
            if (imovel.isNotBlank() && locatario.isNotBlank()) {
                val vCaucao = valorCaucao.replace(",", ".").toDoubleOrNull() ?: 0.0
                if (gerarReciboCaucao && vCaucao <= 0.0) { Toast.makeText(context, "Informe o Caução.", Toast.LENGTH_SHORT).show(); return@Button }
                onSalvar(UnidadeResidencial(id = idUnidade, residencialId = residencialAtivo, condominio = condominioNome, imovel = imovel.trim(), locatario = locatario.trim(), cpf = cpf.trim().ifBlank { "Não informado" }, contato = contato.trim(), chavePix = chavePix.trim(), vencimentoTexto = vencimentoTexto.trim().ifBlank { "Dia 02" }, valorAluguel = aluguel.replace(",", ".").toDoubleOrNull() ?: 0.0, valorAgua = agua.replace(",", ".").toDoubleOrNull() ?: 0.0, tarifaEnergia = tarifaEnergia.replace(",", ".").toDoubleOrNull() ?: 1.21, energiaFixa = energiaFixa, ultimaLeitura = leituraInicial.replace(",", ".").toDoubleOrNull() ?: 0.0, dataLeituraManual = if (definirDataLeituraManual) dataLeituraManual.trim() else "", inicioContrato = inicioContrato.trim().ifBlank { "Não informado" }, vencimentoContrato = vencimentoContrato.trim().ifBlank { "Não informado" }, dataLimiteMoradia = dataLimiteMoradia.trim(), valorCaucao = vCaucao, dataPagamentoCaucao = dataPagamentoCaucao.trim(), nomeArquivoContrato = nomePdf, caminhoContratoPdf = caminhoPdf), gerarReciboCaucao)
            }
        }) { Text("Salvar") }
    }, dismissButton = { TextButton(onDismiss) { Text("Cancelar") } })
}

@Composable
fun DialogLancamentoMensal(
    unidade: UnidadeResidencial, faturaFechadaExistente: FaturaFechada?, onDismiss: () -> Unit,
    onFaturaGerada: (DadosDocumentoGerado, FaturaFechada, Double) -> Unit, onMarcarPago: (FaturaFechada) -> Unit, onReciboGerado: (DadosDocumentoGerado) -> Unit
) {
    val context = LocalContext.current
    val referenciaPadrao = remember { mesAtualFormatado() }
    var referencia by remember { mutableStateOf(faturaFechadaExistente?.referencia ?: referenciaPadrao) }
    var leituraAnteriorTexto by remember { mutableStateOf(formatarNumeroSemVirgulaPonto(unidade.ultimaLeitura)) }
    var leituraAtualTexto by remember { mutableStateOf("") }
    var caminhoFotoMedidor by remember { mutableStateOf(faturaFechadaExistente?.caminhoFotoMedidor ?: "") }
    var arquivoCameraTemp by remember { mutableStateOf<File?>(null) }
    var mostrarQrCode by remember { mutableStateOf(faturaFechadaExistente?.mostrarQrCode ?: true) }
    var chavePixFatura by remember { mutableStateOf(faturaFechadaExistente?.chavePixFatura ?: unidade.chavePix) }
    val previewFotoMedidor = remember(caminhoFotoMedidor) { if (caminhoFotoMedidor.isNotBlank() && File(caminhoFotoMedidor).exists()) carregarBitmapFotoCorrigido(caminhoFotoMedidor, 640) else null }
    val launcherCamera = rememberLauncherForActivityResult(ActivityResultContracts.TakePicture()) { sucesso ->
        val temp = arquivoCameraTemp
        if (sucesso && temp != null && temp.exists() && temp.length() > 0L) { val salvo = otimizarESalvarFotoMedidor(context, unidade.id, temp); temp.delete(); if (salvo != null) caminhoFotoMedidor = salvo }
        else temp?.delete()
    }
    fun dispararCapturaCamera() { val temp = criarArquivoTemporarioCamera(context, unidade.id); if (temp != null) { arquivoCameraTemp = temp; try { launcherCamera.launch(FileProvider.getUriForFile(context, "${context.packageName}.fileprovider", temp)) } catch (e: Exception) { Toast.makeText(context, "Erro na câmera", Toast.LENGTH_SHORT).show() } } }
    val launcherPermissaoCamera = rememberLauncherForActivityResult(ActivityResultContracts.RequestPermission()) { if (it) dispararCapturaCamera() }
    val launcherGaleriaMedidor = rememberLauncherForActivityResult(ActivityResultContracts.OpenDocument()) { uri -> if (uri != null) { val salvo = salvarImagemMedidorDeUri(context, unidade.id, uri); if (salvo != null) caminhoFotoMedidor = salvo } }
    fun iniciarCameraMedidor() { if (ContextCompat.checkSelfPermission(context, Manifest.permission.CAMERA) == PackageManager.PERMISSION_GRANTED) dispararCapturaCamera() else launcherPermissaoCamera.launch(Manifest.permission.CAMERA) }
    val leituraAnterior = leituraAnteriorTexto.replace(",", ".").toDoubleOrNull() ?: unidade.ultimaLeitura
    val leituraAtual = leituraAtualTexto.replace(",", ".").toDoubleOrNull() ?: leituraAnterior
    val consumoEnergia = if (leituraAtual >= leituraAnterior) leituraAtual - leituraAnterior else 0.0
    val totalAluguel = unidade.valorAluguel * 1.0
    val totalAgua = unidade.valorAgua * 1.0
    val totalEnergia = if (unidade.energiaFixa) unidade.tarifaEnergia else consumoEnergia * unidade.tarifaEnergia
    val valorTotal = totalAluguel + totalAgua + totalEnergia
    AlertDialog(onDismissRequest = onDismiss, title = { Text("${unidade.imovel} • ${unidade.locatario}") }, text = {
        Column(Modifier.fillMaxWidth().heightIn(max = 500.dp).verticalScroll(rememberScrollState()), verticalArrangement = Arrangement.spacedBy(8.dp)) {
            faturaFechadaExistente?.let { f -> Card(colors = CardDefaults.cardColors(containerColor = MaterialTheme.colorScheme.tertiaryContainer)) { Column(Modifier.padding(10.dp)) {
                Row(Modifier.fillMaxWidth(), horizontalArrangement = Arrangement.SpaceBetween) { Text("Fatura ativa: ${f.referencia}", fontWeight = FontWeight.Bold); if (f.pago) Text("✓ PAGO", fontWeight = FontWeight.Bold, color = ComposeColor(0xFF2E7D32)) }
                Text("Valor: ${formatarMoeda(f.valorTotal)} (Fechada em ${f.dataFechamento})", style = MaterialTheme.typography.bodySmall)
                if (!f.pago) Button({ onMarcarPago(f) }, Modifier.fillMaxWidth().padding(top = 6.dp)) { Text("Marcar Pago e Gerar Recibo") }
            } } }
            OutlinedTextField(referencia, { referencia = it }, label = { Text("Fatura referente à") }, singleLine = true)
            OutlinedTextField(leituraAnteriorTexto, { leituraAnteriorTexto = it }, label = { Text("Leitura Anterior (kWh)") }, keyboardOptions = KeyboardOptions(keyboardType = KeyboardType.Decimal), singleLine = true)
            OutlinedTextField(leituraAtualTexto, { leituraAtualTexto = it }, label = { Text("Leitura Atual (kWh)") }, keyboardOptions = KeyboardOptions(keyboardType = KeyboardType.Decimal), singleLine = true)
            OutlinedCard(Modifier.fillMaxWidth()) { Column(Modifier.padding(10.dp)) {
                Row(verticalAlignment = Alignment.CenterVertically) { Checkbox(mostrarQrCode, { mostrarQrCode = it }); Text("Exibir QR Code Pix") }
                OutlinedTextField(chavePixFatura, { chavePixFatura = it }, label = { Text("Chave PIX") }, modifier = Modifier.fillMaxWidth(), singleLine = true)
            } }
            OutlinedCard(Modifier.fillMaxWidth()) { Column(Modifier.padding(10.dp)) {
                Text("Foto do medidor", fontWeight = FontWeight.Bold, style = MaterialTheme.typography.labelMedium)
                Row(Modifier.fillMaxWidth(), horizontalArrangement = Arrangement.spacedBy(8.dp)) {
                    OutlinedButton({ iniciarCameraMedidor() }, Modifier.weight(1f)) { Text("Tirar Foto", style = MaterialTheme.typography.labelMedium) }
                    OutlinedButton({ launcherGaleriaMedidor.launch(arrayOf("image/*")) }, Modifier.weight(1f)) { Text("Galeria", style = MaterialTheme.typography.labelMedium) }
                }
                if (previewFotoMedidor != null) { Image(previewFotoMedidor.asImageBitmap(), "Foto", Modifier.fillMaxWidth().height(120.dp), contentScale = ContentScale.Crop); TextButton({ File(caminhoFotoMedidor).delete(); caminhoFotoMedidor = "" }, Modifier.align(Alignment.End)) { Text("Remover", color = MaterialTheme.colorScheme.error) } }
            } }
            Card(colors = CardDefaults.cardColors(containerColor = MaterialTheme.colorScheme.secondaryContainer)) { Column(Modifier.padding(12.dp)) {
                if (!unidade.energiaFixa) Text("Consumo: ${formatarNumero(consumoEnergia)} Kw/h")
                Text("Aluguel: ${formatarMoeda(totalAluguel)}"); Text("Água: ${formatarMoeda(totalAgua)}"); Text("Energia: ${formatarMoeda(totalEnergia)}")
                Spacer(Modifier.height(4.dp)); Text("Valor Total: ${formatarMoeda(valorTotal)}", style = MaterialTheme.typography.titleMedium, fontWeight = FontWeight.Bold)
            } }
            Button({
                val nova = FaturaFechada(unidade.id, referencia.trim().ifBlank { referenciaPadrao }, dataHojeFormatada(), leituraAnterior, leituraAtual, consumoEnergia, unidade.valorAluguel, unidade.valorAgua, unidade.tarifaEnergia, unidade.energiaFixa, totalAluguel, totalAgua, totalEnergia, valorTotal, false, "", caminhoFotoMedidor, mostrarQrCode, chavePixFatura.trim())
                val texto = processarTextoModelo(carregarModeloFatura(context), unidade, nova, dataHojeFormatada(), context)
                onFaturaGerada(DadosDocumentoGerado("FATURA", "Fatura Fechada - ${unidade.imovel}", texto, nova.referencia, faturaFechada = true, unidade = unidade, leituraAnterior = nova.leituraAnterior, leituraAtual = nova.leituraAtual, consumoEnergia = nova.consumoEnergia, valorAluguelUnitario = nova.valorAluguelUnitario, valorAguaUnitario = nova.valorAguaUnitario, tarifaEnergiaUnitaria = nova.tarifaEnergiaUnitaria, energiaFixa = nova.energiaFixa, totalAluguel = nova.totalAluguel, totalAgua = nova.totalAgua, totalEnergia = nova.totalEnergia, valorTotal = nova.valorTotal, caminhoFotoMedidor = caminhoFotoMedidor, mostrarQrCode = mostrarQrCode, chavePixFatura = chavePixFatura.trim()), nova, leituraAtual)
            }, Modifier.fillMaxWidth()) { Text("Fechar e Gerar Fatura PDF") }
            FilledTonalButton({ if (faturaFechadaExistente == null) Toast.makeText(context, "Feche a fatura primeiro.", Toast.LENGTH_SHORT).show() else onReciboGerado(criarDocumentoReciboDaFatura(context, unidade, faturaFechadaExistente)) }, Modifier.fillMaxWidth()) { Text("Gerar Recibo (Hoje)") }
        }
    }, confirmButton = {}, dismissButton = { TextButton(onDismiss) { Text("Fechar") } })
}

@Composable
fun DialogDocumentoGerado(doc: DadosDocumentoGerado, onRegistrarHistorico: (DadosDocumentoGerado, File) -> Unit, onDismiss: () -> Unit) {
    val context = LocalContext.current; val clipboard = LocalClipboardManager.current
    var arquivoPdfGerado by remember { mutableStateOf<File?>(null) }
    LaunchedEffect(doc) {
        val f = withContext(Dispatchers.IO) { gerarPdfNoModelo(context, doc) }
        arquivoPdfGerado = f
        if (f != null) onRegistrarHistorico(doc, f)
    }
    AlertDialog(onDismissRequest = onDismiss, title = { Text(doc.titulo, fontWeight = FontWeight.Bold) }, text = {
        Column(Modifier.fillMaxWidth().heightIn(max = 420.dp).verticalScroll(rememberScrollState()), verticalArrangement = Arrangement.spacedBy(10.dp)) {
            if (doc.tipo == "FATURA" && doc.faturaFechada) Surface(color = MaterialTheme.colorScheme.secondaryContainer) { Text(if (doc.mostrarQrCode) "Fatura fechada! QR Code e foto inclusos." else "Fatura fechada! (Sem QR Code).", Modifier.padding(10.dp), style = MaterialTheme.typography.bodySmall, fontWeight = FontWeight.SemiBold) }
            if (doc.tipo == "RECIBO" && doc.dataEmissaoRecibo.isNotBlank()) Surface(color = MaterialTheme.colorScheme.tertiaryContainer) { Text("Recibo gerado (Data: ${doc.dataEmissaoRecibo})", Modifier.padding(10.dp), style = MaterialTheme.typography.bodySmall, fontWeight = FontWeight.SemiBold) }
            Text(if (arquivoPdfGerado != null) "PDF salvo:\n${arquivoPdfGerado!!.name}" else "Gerando PDF...", style = MaterialTheme.typography.bodyMedium, fontWeight = FontWeight.SemiBold, color = MaterialTheme.colorScheme.primary)
            Text(doc.texto, style = MaterialTheme.typography.bodySmall)
        }
    }, confirmButton = {
        Column(verticalArrangement = Arrangement.spacedBy(6.dp)) {
            arquivoPdfGerado?.let { pdf ->
                Button({ abrirPdfComFileProvider(context, pdf.absolutePath, "Abrir PDF") }, Modifier.fillMaxWidth()) { Text("Abrir PDF") }
                FilledTonalButton({ compartilharPdfComFileProvider(context, pdf) }, Modifier.fillMaxWidth()) { Text("Enviar PDF (WhatsApp)") }
            }
            Row(Modifier.fillMaxWidth(), horizontalArrangement = Arrangement.End) { TextButton({ clipboard.setText(AnnotatedString(doc.texto)); Toast.makeText(context, "Copiado!", Toast.LENGTH_SHORT).show() }) { Text("Copiar Texto") }; TextButton(onDismiss) { Text("Fechar") } }
        }
    }, dismissButton = {})
}

fun isNewerVersion(v1: String, v2: String): Boolean {
    val parts1 = v1.split(".").map { it.toIntOrNull() ?: 0 }
    val parts2 = v2.split(".").map { it.toIntOrNull() ?: 0 }
    val maxLen = maxOf(parts1.size, parts2.size)
    for (i in 0 until maxLen) {
        val p1 = parts1.getOrNull(i) ?: 0
        val p2 = parts2.getOrNull(i) ?: 0
        if (p1 > p2) return true
        if (p1 < p2) return false
    }
    return false
}

fun verificarAtualizacao(
    context: Context,
    onUpdateAvailable: (String, String) -> Unit,
    onNoUpdate: () -> Unit,
    onError: (String) -> Unit
) {
    val appContext = context.applicationContext
    Thread {
        var connection: HttpURLConnection? = null
        try {
            connection = URL("https://api.github.com/repos/kledsonsalves/App-Kitnets/releases/latest").openConnection() as HttpURLConnection
            connection.requestMethod = "GET"; connection.connectTimeout = 20000; connection.readTimeout = 20000
            connection.instanceFollowRedirects = true
            connection.setRequestProperty("Accept", "application/vnd.github+json")
            connection.setRequestProperty("User-Agent", "App-Kitnets-Android")
            connection.connect()
            val code = connection.responseCode
            if (code == HttpURLConnection.HTTP_OK) {
                val response = connection.inputStream.bufferedReader().use { it.readText() }
                val json = JSONObject(response)
                val tagName = json.optString("tag_name", "").removePrefix("v").trim()
                val desc = json.optString("body", "Sem notas de atualização.")
                val currentVersion = try { appContext.packageManager.getPackageInfo(appContext.packageName, 0).versionName ?: "1.16" } catch (_: Exception) { "1.16" }
                if (tagName.isNotBlank() && isNewerVersion(tagName, currentVersion)) {
                    val assets = json.optJSONArray("assets") ?: JSONArray()
                    var url: String? = null
                    for (i in 0 until assets.length()) {
                        val a = assets.getJSONObject(i)
                        if (a.optString("name").endsWith(".apk", ignoreCase = true)) { url = a.optString("browser_download_url").takeIf { it.isNotBlank() }; break }
                    }
                    if (url == null && assets.length() > 0) url = assets.getJSONObject(0).optString("browser_download_url").takeIf { it.isNotBlank() }
                    if (url != null) (context as? ComponentActivity)?.runOnUiThread { onUpdateAvailable(url, desc) }
                    else (context as? ComponentActivity)?.runOnUiThread { onNoUpdate() }
                } else (context as? ComponentActivity)?.runOnUiThread { onNoUpdate() }
            } else {
                val msgHttp = when (code) {
                    HttpURLConnection.HTTP_NOT_FOUND -> "Nenhuma release encontrada no GitHub (HTTP 404)."
                    HttpURLConnection.HTTP_FORBIDDEN -> "Limite de atualizações. Aguarde 1 hora."
                    else -> "Resposta inesperada do GitHub (HTTP $code)."
                }
                (context as? ComponentActivity)?.runOnUiThread { onError(msgHttp) }
            }
        } catch (e: java.io.IOException) { e.printStackTrace(); (context as? ComponentActivity)?.runOnUiThread { onError("Falha de rede ao verificar atualização.") } }
        catch (e: Exception) { e.printStackTrace(); (context as? ComponentActivity)?.runOnUiThread { onError("Erro ao processar verificação de atualização.") } }
        finally { connection?.disconnect() }
    }.start()
}

suspend fun baixarApkEInstalar(context: Context, downloadUrl: String, onProgress: (Int) -> Unit, onComplete: () -> Unit, onError: () -> Unit) {
    withContext(Dispatchers.IO) {
        val apkFile = File(context.cacheDir, "update.apk")
        var connection: HttpURLConnection? = null
        try {
            connection = URL(downloadUrl).openConnection() as HttpURLConnection
            connection.connectTimeout = 30000; connection.readTimeout = 30000; connection.instanceFollowRedirects = true
            connection.setRequestProperty("User-Agent", "App-Kitnets-Android"); connection.connect()
            if (connection.responseCode !in 200..299) error("HTTP ${connection.responseCode}")
            val fileLength = connection.contentLengthLong
            var total = 0L; var ultimoPercentual = -1
            connection.inputStream.buffered(64 * 1024).use { input ->
                FileOutputStream(apkFile).buffered(64 * 1024).use { out ->
                    val buffer = ByteArray(64 * 1024)
                    while (true) {
                        val count = input.read(buffer); if (count < 0) break
                        out.write(buffer, 0, count); total += count
                        if (fileLength > 0) {
                            val pct = ((total * 100) / fileLength).toInt()
                            if (pct != ultimoPercentual) { ultimoPercentual = pct; withContext(Dispatchers.Main) { onProgress(pct) } }
                        }
                    }
                }
            }
            if (fileLength > 0 && total != fileLength) error("Download incompleto")
            val prefsReset = context.getSharedPreferences(PREFS_NAME, Context.MODE_PRIVATE)
            prefsReset.edit().putString(PREF_TEMA, "claro").putString(PREF_ESTILO_CARTAO, "padrao").apply()
            withContext(Dispatchers.Main) { instalarApk(context, apkFile); onComplete() }
        } catch (e: Exception) { e.printStackTrace(); apkFile.delete(); withContext(Dispatchers.Main) { onError() } }
        finally { connection?.disconnect() }
    }
}

fun instalarApk(context: Context, apkFile: File) {
    try {
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O && !context.packageManager.canRequestPackageInstalls()) {
            context.startActivity(Intent(android.provider.Settings.ACTION_MANAGE_UNKNOWN_APP_SOURCES).apply { data = Uri.parse("package:${context.packageName}") })
            Toast.makeText(context, "Permita instalar fontes desconhecidas.", Toast.LENGTH_LONG).show(); return
        }
        val intent = Intent(Intent.ACTION_VIEW).apply {
            setDataAndType(FileProvider.getUriForFile(context, "${context.packageName}.fileprovider", apkFile), "application/vnd.android.package-archive")
            addFlags(Intent.FLAG_GRANT_READ_URI_PERMISSION); addFlags(Intent.FLAG_ACTIVITY_NEW_TASK)
        }
        context.startActivity(intent)
    } catch (e: Exception) { e.printStackTrace(); Toast.makeText(context, "Erro ao abrir instalador.", Toast.LENGTH_SHORT).show() }
}

private fun deletarBackupAntigo(context: Context, nomeArquivo: String) {
    try {
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.Q) {
            val resolver = context.contentResolver
            val selection = "${MediaStore.Downloads.DISPLAY_NAME} = ? AND ${MediaStore.Downloads.RELATIVE_PATH} = ?"
            val selectionArgs = arrayOf(nomeArquivo, "${Environment.DIRECTORY_DOWNLOADS}/")
            resolver.query(MediaStore.Downloads.EXTERNAL_CONTENT_URI, arrayOf(MediaStore.Downloads._ID), selection, selectionArgs, null)?.use { cursor ->
                while (cursor.moveToNext()) { val id = cursor.getLong(0); val uri = ContentUris.withAppendedId(MediaStore.Downloads.EXTERNAL_CONTENT_URI, id); resolver.delete(uri, null, null) }
            }
        } else {
            @Suppress("DEPRECATION") val dir = Environment.getExternalStoragePublicDirectory(Environment.DIRECTORY_DOWNLOADS)
            val arquivoAntigo = File(dir, nomeArquivo); if (arquivoAntigo.exists()) arquivoAntigo.delete()
        }
    } catch (e: Exception) { e.printStackTrace() }
}

private fun limparBackupsAntigos(context: Context, uriNovo: Uri?, nomeArquivo: String) {
    try {
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.Q) {
            val resolver = context.contentResolver
            val novoId = uriNovo?.lastPathSegment?.toLongOrNull()
            val baseNome = nomeArquivo.removeSuffix(".zip")
            val selection = "${MediaStore.Downloads.DISPLAY_NAME} LIKE ? AND ${MediaStore.Downloads.RELATIVE_PATH} = ?"
            val selectionArgs = arrayOf("$baseNome%", "${Environment.DIRECTORY_DOWNLOADS}/")
            val paraRemover = mutableListOf<Uri>()
            resolver.query(MediaStore.Downloads.EXTERNAL_CONTENT_URI, arrayOf(MediaStore.Downloads._ID, MediaStore.Downloads.DISPLAY_NAME), selection, selectionArgs, null)?.use { cursor ->
                while (cursor.moveToNext()) {
                    val id = cursor.getLong(0)
                    val nome = cursor.getString(1) ?: ""
                    val ehDoMesmoTipo = nome.startsWith(baseNome) && nome.endsWith(".zip")
                    if (ehDoMesmoTipo && (novoId == null || id != novoId)) paraRemover.add(ContentUris.withAppendedId(MediaStore.Downloads.EXTERNAL_CONTENT_URI, id))
                }
            }
            paraRemover.forEach { resolver.delete(it, null, null) }
        } else {
            @Suppress("DEPRECATION") val dir = Environment.getExternalStoragePublicDirectory(Environment.DIRECTORY_DOWNLOADS)
            val baseNome = nomeArquivo.removeSuffix(".zip")
            dir.listFiles()?.forEach { arquivo ->
                if (arquivo.isFile && arquivo.name.startsWith(baseNome) && arquivo.name.endsWith(".zip") && arquivo.name != nomeArquivo) arquivo.delete()
            }
        }
    } catch (e: Exception) { e.printStackTrace() }
}

private const val BACKUP_SCHEMA_VERSION = 2
private const val PREF_ULTIMA_VERSAO_EXECUTADA = "ultima_versao_executada"
private const val NOME_BACKUP_PRE_ATUALIZACAO = "MeusImoveis_Backup_PreAtualizacao.zip"
private val PASTAS_BACKUP = listOf("contratos", "documentos_pdf", "fotos_medidores", "notas_fiscais", PASTA_IMAGENS_APP, "recibos")

private fun verificarBackupPreAtualizacao(context: Context) {
    Thread {
        try {
            val prefs = context.getSharedPreferences(PREFS_NAME, Context.MODE_PRIVATE)
            val versaoAtual = obterVersaoApp(context)
            val ultimaVersao = prefs.getString(PREF_ULTIMA_VERSAO_EXECUTADA, null)
            if (ultimaVersao == null) {
                prefs.edit().putString(PREF_ULTIMA_VERSAO_EXECUTADA, versaoAtual).apply()
                return@Thread
            }
            if (ultimaVersao != versaoAtual) {
                val gerado = gerarBackupZip(context, NOME_BACKUP_PRE_ATUALIZACAO) != null
                if (gerado) {
                    prefs.edit().putString(PREF_ULTIMA_VERSAO_EXECUTADA, versaoAtual).apply()
                    android.os.Handler(android.os.Looper.getMainLooper()).post {
                        Toast.makeText(context, "Backup pré-atualização salvo em Downloads.", Toast.LENGTH_LONG).show()
                    }
                }
            }
        } catch (e: Exception) { e.printStackTrace() }
    }.start()
}

private fun obterVersaoApp(context: Context): String = try {
    context.packageManager.getPackageInfo(context.packageName, 0).versionName ?: "desconhecida"
} catch (_: Exception) { "desconhecida" }

private fun prefsParaJson(prefs: SharedPreferences): JSONObject {
    val obj = JSONObject()
    prefs.all.forEach { (chave, valor) ->
        val item = JSONObject()
        when (valor) {
            is String -> { item.put("tipo", "string"); item.put("valor", valor) }
            is Int -> { item.put("tipo", "int"); item.put("valor", valor) }
            is Long -> { item.put("tipo", "long"); item.put("valor", valor) }
            is Float -> { item.put("tipo", "float"); item.put("valor", valor.toDouble()) }
            is Boolean -> { item.put("tipo", "boolean"); item.put("valor", valor) }
            is Set<*> -> {
                val arr = JSONArray()
                valor.forEach { arr.put(it?.toString() ?: "") }
                item.put("tipo", "string_set"); item.put("valor", arr)
            }
            else -> { item.put("tipo", "string"); item.put("valor", valor.toString()) }
        }
        obj.put(chave, item)
    }
    return obj
}

private fun aplicarPreferenciasDeJson(prefs: SharedPreferences, obj: JSONObject?) {
    if (obj == null) return
    val editor = prefs.edit()
    obj.keys().forEach { chave ->
        val item = obj.optJSONObject(chave) ?: return@forEach
        when (item.optString("tipo")) {
            "string" -> editor.putString(chave, item.optString("valor", ""))
            "int" -> editor.putInt(chave, item.optInt("valor", 0))
            "long" -> editor.putLong(chave, item.optLong("valor", 0L))
            "float" -> editor.putFloat(chave, item.optDouble("valor", 0.0).toFloat())
            "boolean" -> editor.putBoolean(chave, item.optBoolean("valor", false))
            "string_set" -> {
                val arr = item.optJSONArray("valor") ?: JSONArray()
                val valores = mutableSetOf<String>()
                for (i in 0 until arr.length()) valores.add(arr.optString(i))
                editor.putStringSet(chave, valores)
            }
        }
    }
    editor.apply()
}

private fun contarItensDoBackup(valor: String?): Int = try {
    JSONArray(valor ?: "[]").length()
} catch (_: Exception) { 0 }

private fun listarArquivosBackup(context: Context): List<File> {
    val arquivos = mutableListOf<File>()
    PASTAS_BACKUP.forEach { pasta ->
        val dir = File(context.filesDir, pasta)
        if (dir.exists()) arquivos.addAll(dir.walkTopDown().filter { it.isFile }.toList())
    }
    return arquivos
}

private fun sha256DoArquivo(arquivo: File): String {
    return try {
        val digest = MessageDigest.getInstance("SHA-256")
        arquivo.inputStream().use { input ->
            val buffer = ByteArray(8192)
            while (true) {
                val lido = input.read(buffer)
                if (lido <= 0) break
                digest.update(buffer, 0, lido)
            }
        }
        digest.digest().joinToString("") { "%02x".format(it) }
    } catch (_: Exception) { "" }
}

private fun construirBackupV2(context: Context): JSONObject {
    val prefs = context.getSharedPreferences(PREFS_NAME, Context.MODE_PRIVATE)
    val prefsObra = context.getSharedPreferences(PREFS_OBRA, Context.MODE_PRIVATE)
    val manifest = JSONArray()
    listarArquivosBackup(context).forEach { arquivo ->
        manifest.put(JSONObject().apply {
            put("caminho", arquivo.relativeTo(context.filesDir).invariantSeparatorsPath)
            put("tamanho", arquivo.length())
            put("sha256", sha256DoArquivo(arquivo))
        })
    }
    return JSONObject().apply {
        put("schema_version", BACKUP_SCHEMA_VERSION)
        put("app_version", obterVersaoApp(context))
        put("gerado_em", SimpleDateFormat("yyyy-MM-dd'T'HH:mm:ss", Locale("pt", "BR")).format(Date()))
        put("preferencias_app", prefsParaJson(prefs))
        put("preferencias_obra", prefsParaJson(prefsObra))
        put("resumo", JSONObject().apply {
            put("unidades", contarItensDoBackup(prefs.getString("unidades_v5", "[]")))
            put("faturas", contarItensDoBackup(prefs.getString("faturas_fechadas_v1", "[]")))
            put("documentos", contarItensDoBackup(prefs.getString("historico_documentos_v1", "[]")))
            put("contratos_encerrados", contarItensDoBackup(prefs.getString("contratos_encerrados_v1", "[]")))
            put("despesas", contarItensDoBackup(prefs.getString("despesas_v1", "[]")))
            put("pagamentos", contarItensDoBackup(prefs.getString(CHAVE_HISTORICO_PAGAMENTOS, "[]")))
        })
        put("arquivos", manifest)
    }
}

fun gerarBackupZip(context: Context, nomeArquivo: String): File? {
    return try {
        deletarBackupAntigo(context, nomeArquivo)
        val prefs = context.getSharedPreferences(PREFS_NAME, Context.MODE_PRIVATE)
        val prefsObra = context.getSharedPreferences(PREFS_OBRA, Context.MODE_PRIVATE)
        val jsonData = JSONObject().apply {
            put("unidades_v5", prefs.getString("unidades_v5", "[]"))
            put("faturas_fechadas_v1", prefs.getString("faturas_fechadas_v1", "[]"))
            put("historico_documentos_v1", prefs.getString("historico_documentos_v1", "[]"))
            put("contratos_encerrados_v1", prefs.getString("contratos_encerrados_v1", "[]"))
            put("despesas_v1", prefs.getString("despesas_v1", "[]"))
            put(CHAVE_HISTORICO_PAGAMENTOS, prefs.getString(CHAVE_HISTORICO_PAGAMENTOS, "[]"))
            put("nome_locador", prefs.getString("nome_locador", ""))
            put("cpf_locador", prefs.getString("cpf_locador", ""))
            put("residencial_ativo", prefs.getString(PREF_RESIDENCIAL_ATIVO, RESIDENCIAL_LARA))
            put("estilo_cartao", prefs.getString(PREF_ESTILO_CARTAO, "padrao"))
            put(PREF_ULTIMO_RELATORIO_MENSAL, prefs.getString(PREF_ULTIMO_RELATORIO_MENSAL, ""))
            put("servicos_mao_de_obra", prefsObra.getString(CHAVE_SERVICOS, "[]"))
            put("notas_fiscais", prefsObra.getString(CHAVE_NOTAS_FISCAIS, "[]"))
            put(CHAVE_DADOS_LOCADOR_LARA, prefs.getString(CHAVE_DADOS_LOCADOR_LARA, ""))
            put(CHAVE_DADOS_LOCADOR_LIMA, prefs.getString(CHAVE_DADOS_LOCADOR_LIMA, ""))
            put(CHAVE_CLAUSULAS_LARA, prefs.getString(CHAVE_CLAUSULAS_LARA, ""))
            put(CHAVE_CLAUSULAS_LIMA, prefs.getString(CHAVE_CLAUSULAS_LIMA, ""))
            put(CHAVE_CONTATOS_LOCATARIO, prefs.getString(CHAVE_CONTATOS_LOCATARIO, "{}"))
            put("tema_app", prefs.getString(PREF_TEMA, "escuro"))
        }
        val jsonV2 = construirBackupV2(context)
        val tempDir = File(context.cacheDir, "backup_temp").apply { mkdirs() }
        val jsonFile = File(tempDir, "backup_data.json").apply { writeText(jsonData.toString()) }
        val jsonV2File = File(tempDir, "backup_v2.json").apply { writeText(jsonV2.toString()) }
        val zipCache = File(context.cacheDir, nomeArquivo)
        FileOutputStream(zipCache).use { out -> zipDirectory(context, out, jsonFile, jsonV2File) }
        var uriNovo: Uri? = null
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.Q) {
            val resolver = context.contentResolver
            val values = ContentValues().apply {
                put(MediaStore.Downloads.DISPLAY_NAME, nomeArquivo); put(MediaStore.Downloads.MIME_TYPE, "application/zip")
                put(MediaStore.Downloads.RELATIVE_PATH, Environment.DIRECTORY_DOWNLOADS); put(MediaStore.Downloads.IS_PENDING, 1)
            }
            uriNovo = resolver.insert(MediaStore.Downloads.EXTERNAL_CONTENT_URI, values)
            if (uriNovo != null) {
                resolver.openOutputStream(uriNovo)?.use { out -> zipCache.inputStream().use { it.copyTo(out) } }
                values.clear(); values.put(MediaStore.Downloads.IS_PENDING, 0); resolver.update(uriNovo, values, null, null)
            }
        } else {
            @Suppress("DEPRECATION") val dir = Environment.getExternalStoragePublicDirectory(Environment.DIRECTORY_DOWNLOADS); dir.mkdirs()
            zipCache.copyTo(File(dir, nomeArquivo), true)
        }
        limparBackupsAntigos(context, uriNovo, nomeArquivo)
        tempDir.deleteRecursively(); zipCache
    } catch (e: Exception) { e.printStackTrace(); null }
}

private fun zipDirectory(context: Context, outputStream: OutputStream, jsonFile: File, jsonV2File: File) {
    ZipOutputStream(outputStream).use { zos ->
        zos.putNextEntry(ZipEntry("backup_data.json")); FileInputStream(jsonFile).use { it.copyTo(zos) }; zos.closeEntry()
        zos.putNextEntry(ZipEntry("backup_v2.json")); FileInputStream(jsonV2File).use { it.copyTo(zos) }; zos.closeEntry()
        PASTAS_BACKUP.forEach { pasta ->
            val dir = File(context.filesDir, pasta)
            if (!dir.exists()) return@forEach
            dir.walkTopDown().filter { it.isFile }.forEach { arquivo ->
                val nomeEntrada = arquivo.relativeTo(context.filesDir).invariantSeparatorsPath
                zos.putNextEntry(ZipEntry(nomeEntrada))
                FileInputStream(arquivo).use { it.copyTo(zos) }
                zos.closeEntry()
            }
        }
    }
}

private fun copiarPastaRestaurada(origem: File, destino: File) {
    origem.walkTopDown().filter { it.isFile }.forEach { arquivo ->
        val relativo = arquivo.relativeTo(origem)
        val alvo = File(destino, relativo.path)
        alvo.parentFile?.mkdirs()
        arquivo.copyTo(alvo, overwrite = true)
    }
}

fun restaurarBackupZip(context: Context, uri: Uri): Boolean {
    val prefsSnapshotApp = context.getSharedPreferences(PREFS_NAME, Context.MODE_PRIVATE)
    val prefsSnapshotObra = context.getSharedPreferences(PREFS_OBRA, Context.MODE_PRIVATE)
    val snapshotApp = prefsParaJson(prefsSnapshotApp)
    val snapshotObra = prefsParaJson(prefsSnapshotObra)
    return try {
        val tempExtractDir = File(context.cacheDir, "restore_extract_${System.currentTimeMillis()}").apply { mkdirs() }
        var jsonLegadoStr: String? = null
        var jsonV2Str: String? = null
        var jsonResidencialStr: String? = null
        context.contentResolver.openInputStream(uri)?.use { inputStream ->
            ZipInputStream(inputStream).use { zis ->
                var entry = zis.nextEntry
                while (entry != null) {
                    val cleanName = entry.name.replace("\\", "/")
                    if (!entry.isDirectory && !cleanName.contains("..")) {
                        if (cleanName == "backup_data.json") {
                            jsonLegadoStr = zis.readBytes().toString(Charsets.UTF_8)
                        } else if (cleanName == "backup_v2.json") {
                            jsonV2Str = zis.readBytes().toString(Charsets.UTF_8)
                        } else if (cleanName == "backup_residencial.json") {
                            jsonResidencialStr = zis.readBytes().toString(Charsets.UTF_8)
                        } else if (PASTAS_BACKUP.any { cleanName.startsWith("$it/") }) {
                            val outFile = File(tempExtractDir, cleanName)
                            outFile.parentFile?.mkdirs()
                            FileOutputStream(outFile).use { zis.copyTo(it) }
                        }
                    }
                    zis.closeEntry(); entry = zis.nextEntry
                }
            }
        }
        if (jsonLegadoStr == null && jsonV2Str == null && jsonResidencialStr == null) {
            tempExtractDir.deleteRecursively()
            return false
        }
        val prefs = context.getSharedPreferences(PREFS_NAME, Context.MODE_PRIVATE)
        val prefsObra = context.getSharedPreferences(PREFS_OBRA, Context.MODE_PRIVATE)
        val jsonV2 = try { jsonV2Str?.let { JSONObject(it) } } catch (_: Exception) { null }
        val jsonResidencial = try { jsonResidencialStr?.let { JSONObject(it) } } catch (_: Exception) { null }
        if (jsonResidencial != null && jsonResidencial.optString("tipo") == "RESIDENCIAL") {
            aplicarBackupResidencial(context, jsonResidencial)
        } else if (jsonV2 != null) {
            aplicarPreferenciasDeJson(prefs, jsonV2.optJSONObject("preferencias_app"))
            aplicarPreferenciasDeJson(prefsObra, jsonV2.optJSONObject("preferencias_obra"))
            prefs.edit().putString(PREF_ULTIMO_BACKUP, dataHojeFormatada()).putBoolean(PREF_ONBOARDING_CONCLUIDO, true).apply()
        } else {
            val json = JSONObject(jsonLegadoStr ?: "{}")
            prefs.edit().apply {
                putString("unidades_v5", json.optString("unidades_v5", "[]"))
                putString("faturas_fechadas_v1", json.optString("faturas_fechadas_v1", "[]"))
                putString("historico_documentos_v1", json.optString("historico_documentos_v1", "[]"))
                putString("contratos_encerrados_v1", json.optString("contratos_encerrados_v1", "[]"))
                putString("despesas_v1", json.optString("despesas_v1", "[]"))
                putString(CHAVE_HISTORICO_PAGAMENTOS, json.optString(CHAVE_HISTORICO_PAGAMENTOS, "[]"))
                putString("nome_locador", json.optString("nome_locador", ""))
                putString("cpf_locador", json.optString("cpf_locador", ""))
                putString(PREF_RESIDENCIAL_ATIVO, json.optString(PREF_RESIDENCIAL_ATIVO, RESIDENCIAL_LARA))
                putString(PREF_ESTILO_CARTAO, json.optString(PREF_ESTILO_CARTAO, "padrao"))
                putString(PREF_ULTIMO_RELATORIO_MENSAL, json.optString(PREF_ULTIMO_RELATORIO_MENSAL, ""))
                putString(PREF_ULTIMO_BACKUP, dataHojeFormatada())
                putString(CHAVE_DADOS_LOCADOR_LARA, json.optString(CHAVE_DADOS_LOCADOR_LARA, ""))
                putString(CHAVE_DADOS_LOCADOR_LIMA, json.optString(CHAVE_DADOS_LOCADOR_LIMA, ""))
                putString(CHAVE_CLAUSULAS_LARA, json.optString(CHAVE_CLAUSULAS_LARA, ""))
                putString(CHAVE_CLAUSULAS_LIMA, json.optString(CHAVE_CLAUSULAS_LIMA, ""))
                putString(CHAVE_CONTATOS_LOCATARIO, json.optString(CHAVE_CONTATOS_LOCATARIO, "{}"))
                val temaLegado = json.optString("tema_app", "")
                if (temaLegado.isNotBlank()) putString(PREF_TEMA, temaLegado)
                apply()
            }
            prefsObra.edit().apply {
                putString(CHAVE_SERVICOS, json.optString("servicos_mao_de_obra", "[]"))
                putString(CHAVE_NOTAS_FISCAIS, json.optString("notas_fiscais", "[]"))
                apply()
            }
        }
        PASTAS_BACKUP.forEach { pasta ->
            val origemPasta = File(tempExtractDir, pasta)
            if (origemPasta.exists()) {
                val destinoPasta = File(context.filesDir, pasta).apply { mkdirs() }
                copiarPastaRestaurada(origemPasta, destinoPasta)
            }
        }
        tempExtractDir.deleteRecursively(); true
    } catch (e: Exception) {
        e.printStackTrace()
        try {
            aplicarPreferenciasDeJson(prefsSnapshotApp, snapshotApp)
            aplicarPreferenciasDeJson(prefsSnapshotObra, snapshotObra)
        } catch (_: Exception) {}
        false
    }
}

fun carregarResidenciais(context: Context): List<ResidencialInfo> {
    val prefs = context.getSharedPreferences(PREFS_NAME, Context.MODE_PRIVATE)
    val raw = prefs.getString(PREF_RESIDENCIAIS_CADASTRADOS, "").orEmpty()
    if (raw.isNotBlank()) {
        try {
            val arr = JSONArray(raw)
            val lista = mutableListOf<ResidencialInfo>()
            for (i in 0 until arr.length()) {
                val o = arr.optJSONObject(i) ?: continue
                val id = o.optString("id").trim()
                val nome = o.optString("nome").trim()
                if (id.isNotBlank() && nome.isNotBlank()) {
                    lista.add(ResidencialInfo(id, nome, o.optString("endereco", "")))
                }
            }
            if (lista.isNotEmpty()) return lista
        } catch (_: Exception) {}
    }
    return if (haDadosLegados(context)) migrarResidenciaisIniciais(context) else emptyList()
}

private fun haDadosLegados(context: Context): Boolean {
    val prefs = context.getSharedPreferences(PREFS_NAME, Context.MODE_PRIVATE)
    return prefs.getBoolean(PREF_ONBOARDING_CONCLUIDO, false) ||
        prefs.contains("unidades_v5") ||
        prefs.contains(CHAVE_DADOS_LOCADOR_LARA) ||
        prefs.contains(CHAVE_DADOS_LOCADOR_LIMA) ||
        prefs.contains(PREF_NOME_RESIDENCIAL_PRINCIPAL)
}

private fun migrarResidenciaisIniciais(context: Context): List<ResidencialInfo> {
    val prefs = context.getSharedPreferences(PREFS_NAME, Context.MODE_PRIVATE)
    val nomeLara = prefs.getString(PREF_NOME_RESIDENCIAL_PRINCIPAL, "").orEmpty().ifBlank {
        if (prefs.contains("unidades_v5")) NOME_RESIDENCIAL_PADRAO_LARA else NOME_RESIDENCIAL_PADRAO_LARA
    }
    val nomeLima = prefs.getString(PREF_NOME_RESIDENCIAL_LIMA, "").orEmpty().ifBlank { NOME_RESIDENCIAL_PADRAO_LIMA }
    val enderecoLara = prefs.getString(PREF_ENDERECO_RESIDENCIAL, "").orEmpty()
    val lista = listOf(
        ResidencialInfo(RESIDENCIAL_LARA, nomeLara, enderecoLara),
        ResidencialInfo(RESIDENCIAL_LIMA, nomeLima, "")
    )
    salvarResidenciais(context, lista)
    return lista
}

fun salvarResidenciais(context: Context, residenciais: List<ResidencialInfo>) {
    val arr = JSONArray()
    residenciais.forEach { r ->
        arr.put(JSONObject().apply {
            put("id", r.id)
            put("nome", r.nome)
            put("endereco", r.endereco)
        })
    }
    context.getSharedPreferences(PREFS_NAME, Context.MODE_PRIVATE)
        .edit().putString(PREF_RESIDENCIAIS_CADASTRADOS, arr.toString()).apply()
}

fun garantirResidenciaisMigrados(context: Context) {
    val prefs = context.getSharedPreferences(PREFS_NAME, Context.MODE_PRIVATE)
    if (!prefs.contains(PREF_RESIDENCIAIS_CADASTRADOS) && haDadosLegados(context)) {
        migrarResidenciaisIniciais(context)
    }
}

fun garantirResidenciaisAposRestauracao(context: Context) {
    val prefs = context.getSharedPreferences(PREFS_NAME, Context.MODE_PRIVATE)
    val ativo = prefs.getString(PREF_RESIDENCIAL_ATIVO, "").orEmpty()
    if (ativo.isBlank()) return
    val lista = carregarResidenciais(context).toMutableList()
    if (lista.any { it.id == ativo }) return
    val nome = when (ativo) {
        RESIDENCIAL_LARA -> prefs.getString(PREF_NOME_RESIDENCIAL_PRINCIPAL, "").orEmpty().ifBlank { NOME_RESIDENCIAL_PADRAO_LARA }
        RESIDENCIAL_LIMA -> prefs.getString(PREF_NOME_RESIDENCIAL_LIMA, "").orEmpty().ifBlank { NOME_RESIDENCIAL_PADRAO_LIMA }
        else -> "Meu Residencial"
    }
    val endereco = if (ativo == RESIDENCIAL_LARA) prefs.getString(PREF_ENDERECO_RESIDENCIAL, "").orEmpty() else ""
    lista.add(0, ResidencialInfo(ativo, nome, endereco))
    salvarResidenciais(context, lista)
}

fun adicionarResidencial(context: Context, nome: String, endereco: String): ResidencialInfo {
    val lista = carregarResidenciais(context).toMutableList()
    val novo = ResidencialInfo(
        id = "residencial_" + UUID.randomUUID().toString().replace("-", "").take(12),
        nome = nome.trim(),
        endereco = endereco.trim()
    )
    lista.add(novo)
    salvarResidenciais(context, lista)
    return novo
}

fun atualizarResidencial(context: Context, atualizado: ResidencialInfo) {
    val lista = carregarResidenciais(context).map { if (it.id == atualizado.id) atualizado else it }
    salvarResidenciais(context, lista)
    val prefs = context.getSharedPreferences(PREFS_NAME, Context.MODE_PRIVATE)
    prefs.edit().apply {
        when (atualizado.id) {
            RESIDENCIAL_LARA -> {
                putString(PREF_NOME_RESIDENCIAL_PRINCIPAL, atualizado.nome)
                putString(PREF_ENDERECO_RESIDENCIAL, atualizado.endereco)
            }
            RESIDENCIAL_LIMA -> putString(PREF_NOME_RESIDENCIAL_LIMA, atualizado.nome)
        }
        apply()
    }
}

fun nomeResidencialPara(context: Context, residencialId: String): String {
    carregarResidenciais(context).firstOrNull { it.id == residencialId }?.let { return it.nome }
    val prefs = context.getSharedPreferences(PREFS_NAME, Context.MODE_PRIVATE)
    return if (residencialId == RESIDENCIAL_LIMA) {
        prefs.getString(PREF_NOME_RESIDENCIAL_LIMA, "").orEmpty().ifBlank { NOME_RESIDENCIAL_PADRAO_LIMA }
    } else {
        prefs.getString(PREF_NOME_RESIDENCIAL_PRINCIPAL, "").orEmpty().ifBlank { "Meu Residencial" }
    }
}

fun enderecoResidencialPara(context: Context, residencialId: String): String =
    carregarResidenciais(context).firstOrNull { it.id == residencialId }?.endereco.orEmpty()

private fun chaveDadosLocadorDe(residencialId: String): String = when (residencialId) {
    RESIDENCIAL_LARA -> CHAVE_DADOS_LOCADOR_LARA
    RESIDENCIAL_LIMA -> CHAVE_DADOS_LOCADOR_LIMA
    else -> "dados_locador_$residencialId"
}

private fun chaveClausulasDe(residencialId: String): String = when (residencialId) {
    RESIDENCIAL_LARA -> CHAVE_CLAUSULAS_LARA
    RESIDENCIAL_LIMA -> CHAVE_CLAUSULAS_LIMA
    else -> "clausulas_$residencialId"
}

private fun filtrarArrayPorCampo(raw: String?, campo: String, valores: Set<String>): JSONArray {
    val resultado = JSONArray()
    try {
        val arr = JSONArray(raw ?: "[]")
        for (i in 0 until arr.length()) {
            val o = arr.optJSONObject(i) ?: continue
            if (o.optString(campo) in valores) resultado.put(o)
        }
    } catch (_: Exception) {}
    return resultado
}

private fun removerDoArrayPorCampo(raw: String?, campo: String, valores: Set<String>): JSONArray {
    val resultado = JSONArray()
    try {
        val arr = JSONArray(raw ?: "[]")
        for (i in 0 until arr.length()) {
            val o = arr.optJSONObject(i) ?: continue
            if (o.optString(campo) !in valores) resultado.put(o)
        }
    } catch (_: Exception) {}
    return resultado
}

private fun anexarArray(destino: JSONArray, origem: JSONArray?) {
    if (origem == null) return
    for (i in 0 until origem.length()) {
        val o = origem.optJSONObject(i)
        if (o != null) destino.put(o)
    }
}

private fun construirBackupResidencial(context: Context, residencialId: String): JSONObject {
    val prefs = context.getSharedPreferences(PREFS_NAME, Context.MODE_PRIVATE)
    val unidadesArr = JSONArray(prefs.getString("unidades_v5", "[]"))
    val unidades = JSONArray()
    val idsUnidades = mutableSetOf<String>()
    for (i in 0 until unidadesArr.length()) {
        val u = unidadesArr.optJSONObject(i) ?: continue
        if (u.optString("residencialId", RESIDENCIAL_LARA) == residencialId) {
            unidades.put(u)
            val id = u.optString("id")
            if (id.isNotBlank()) idsUnidades.add(id)
        }
    }
    val faturas = filtrarArrayPorCampo(prefs.getString("faturas_fechadas_v1", "[]"), "unidadeId", idsUnidades)
    val documentos = filtrarArrayPorCampo(prefs.getString("historico_documentos_v1", "[]"), "unidadeId", idsUnidades)
    val pagamentos = filtrarArrayPorCampo(prefs.getString(CHAVE_HISTORICO_PAGAMENTOS, "[]"), "unidadeId", idsUnidades)
    val despesas = filtrarArrayPorCampo(prefs.getString("despesas_v1", "[]"), "residencialId", setOf(residencialId))
    val contratos = JSONArray()
    try {
        val arr = JSONArray(prefs.getString("contratos_encerrados_v1", "[]"))
        for (i in 0 until arr.length()) {
            val r = arr.optJSONObject(i) ?: continue
            val u = r.optJSONObject("unidade")
            if ((u?.optString("residencialId", RESIDENCIAL_LARA) ?: "") == residencialId) contratos.put(r)
        }
    } catch (_: Exception) {}
    val contatosOrigem = try { JSONObject(prefs.getString(CHAVE_CONTATOS_LOCATARIO, "{}") ?: "{}") } catch (_: Exception) { JSONObject() }
    val contatos = JSONObject()
    idsUnidades.forEach { id -> contatosOrigem.optJSONArray(id)?.let { contatos.put(id, it) } }
    val dadosLocador = prefs.getString(chaveDadosLocadorDe(residencialId), "") ?: ""
    val nomeResidencial = try { JSONObject(dadosLocador).optString("nomeResidencial") } catch (_: Exception) { "" }
    val arquivos = mutableListOf<File>()
    for (i in 0 until unidades.length()) {
        val u = unidades.optJSONObject(i) ?: continue
        fun add(caminho: String) { if (caminho.isNotBlank()) { val f = File(caminho); if (f.exists()) arquivos.add(f) } }
        add(u.optString("caminhoContratoPdf"))
    }
    for (i in 0 until documentos.length()) addArquivoSeExistir(documentos.optJSONObject(i)?.optString("caminhoPdf"), arquivos)
    for (i in 0 until faturas.length()) addArquivoSeExistir(faturas.optJSONObject(i)?.optString("caminhoFotoMedidor"), arquivos)
    File(context.filesDir, PASTA_IMAGENS_APP).listFiles()?.forEach { f ->
        if (f.isFile && f.name.endsWith("_$residencialId.png")) arquivos.add(f)
    }
    val manifest = JSONArray()
    arquivos.distinctBy { it.absolutePath }.forEach { f ->
        manifest.put(JSONObject().apply {
            put("caminho", f.relativeTo(context.filesDir).invariantSeparatorsPath)
            put("tamanho", f.length())
            put("sha256", sha256DoArquivo(f))
        })
    }
    return JSONObject().apply {
        put("schema_version", 3)
        put("tipo", "RESIDENCIAL")
        put("residencial_id", residencialId)
        put("residencial_nome", nomeResidencial.ifBlank { if (residencialId == RESIDENCIAL_LIMA) "Residencial Lima" else "Residencial Lara Alves" })
        put("gerado_em", SimpleDateFormat("yyyy-MM-dd'T'HH:mm:ss", Locale("pt", "BR")).format(Date()))
        put("app_version", obterVersaoApp(context))
        put("unidades", unidades)
        put("faturas", faturas)
        put("documentos", documentos)
        put("pagamentos", pagamentos)
        put("despesas", despesas)
        put("contratos_encerrados", contratos)
        put("contatos", contatos)
        put("proprietario", dadosLocador)
        put("clausulas", prefs.getString(chaveClausulasDe(residencialId), "") ?: "")
        put("arquivos", manifest)
    }
}

private fun addArquivoSeExistir(caminho: String?, lista: MutableList<File>) {
    if (caminho.isNullOrBlank()) return
    val f = File(caminho)
    if (f.exists() && f.isFile) lista.add(f)
}

private fun zipBackupResidencial(context: Context, outputStream: OutputStream, jsonFile: File, arquivos: List<File>) {
    ZipOutputStream(outputStream).use { zos ->
        zos.putNextEntry(ZipEntry("backup_residencial.json"))
        FileInputStream(jsonFile).use { it.copyTo(zos) }
        zos.closeEntry()
        arquivos.distinctBy { it.absolutePath }.forEach { arquivo ->
            val nomeEntrada = arquivo.relativeTo(context.filesDir).invariantSeparatorsPath
            zos.putNextEntry(ZipEntry(nomeEntrada))
            FileInputStream(arquivo).use { it.copyTo(zos) }
            zos.closeEntry()
        }
    }
}

fun gerarBackupResidencialZip(context: Context, residencialId: String, nomeArquivo: String): File? {
    return try {
        val json = construirBackupResidencial(context, residencialId)
        val tempDir = File(context.cacheDir, "backup_residencial_temp").apply { mkdirs() }
        val jsonFile = File(tempDir, "backup_residencial.json").apply { writeText(json.toString()) }
        val arquivos = mutableListOf<File>()
        val manifest = json.optJSONArray("arquivos") ?: JSONArray()
        for (i in 0 until manifest.length()) {
            val caminho = manifest.optJSONObject(i)?.optString("caminho") ?: continue
            val f = File(context.filesDir, caminho)
            if (f.exists()) arquivos.add(f)
        }
        val zipCache = File(context.cacheDir, nomeArquivo)
        FileOutputStream(zipCache).use { out -> zipBackupResidencial(context, out, jsonFile, arquivos) }
        var uriNovo: Uri? = null
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.Q) {
            val resolver = context.contentResolver
            val values = ContentValues().apply {
                put(MediaStore.Downloads.DISPLAY_NAME, nomeArquivo)
                put(MediaStore.Downloads.MIME_TYPE, "application/zip")
                put(MediaStore.Downloads.RELATIVE_PATH, Environment.DIRECTORY_DOWNLOADS)
                put(MediaStore.Downloads.IS_PENDING, 1)
            }
            uriNovo = resolver.insert(MediaStore.Downloads.EXTERNAL_CONTENT_URI, values)
            if (uriNovo != null) {
                resolver.openOutputStream(uriNovo)?.use { out -> zipCache.inputStream().use { it.copyTo(out) } }
                values.clear(); values.put(MediaStore.Downloads.IS_PENDING, 0); resolver.update(uriNovo, values, null, null)
            }
        } else {
            @Suppress("DEPRECATION") val dir = Environment.getExternalStoragePublicDirectory(Environment.DIRECTORY_DOWNLOADS)
            dir.mkdirs()
            zipCache.copyTo(File(dir, nomeArquivo), true)
        }
        limparBackupsAntigos(context, uriNovo, nomeArquivo)
        tempDir.deleteRecursively()
        zipCache
    } catch (e: Exception) { e.printStackTrace(); null }
}

private fun aplicarBackupResidencial(context: Context, json: JSONObject) {
    val residencialId = json.optString("residencial_id")
    if (residencialId.isBlank()) return
    val prefs = context.getSharedPreferences(PREFS_NAME, Context.MODE_PRIVATE)
    val atuaisUnidades = JSONArray(prefs.getString("unidades_v5", "[]"))
    val idsAntigos = mutableSetOf<String>()
    for (i in 0 until atuaisUnidades.length()) {
        val u = atuaisUnidades.optJSONObject(i) ?: continue
        if (u.optString("residencialId", RESIDENCIAL_LARA) == residencialId) {
            val id = u.optString("id"); if (id.isNotBlank()) idsAntigos.add(id)
        }
    }
    val novasUnidades = json.optJSONArray("unidades") ?: JSONArray()
    val idsNovos = mutableSetOf<String>()
    for (i in 0 until novasUnidades.length()) {
        val id = novasUnidades.optJSONObject(i)?.optString("id") ?: ""
        if (id.isNotBlank()) idsNovos.add(id)
    }
    val idsTodos = idsAntigos + idsNovos
    val unidadesFinal = JSONArray()
    for (i in 0 until atuaisUnidades.length()) {
        val u = atuaisUnidades.optJSONObject(i) ?: continue
        if (u.optString("residencialId", RESIDENCIAL_LARA) != residencialId) unidadesFinal.put(u)
    }
    anexarArray(unidadesFinal, novasUnidades)
    prefs.edit().putString("unidades_v5", unidadesFinal.toString()).apply()

    val faturasFinal = removerDoArrayPorCampo(prefs.getString("faturas_fechadas_v1", "[]"), "unidadeId", idsTodos)
    anexarArray(faturasFinal, json.optJSONArray("faturas"))
    prefs.edit().putString("faturas_fechadas_v1", faturasFinal.toString()).apply()

    val docsFinal = removerDoArrayPorCampo(prefs.getString("historico_documentos_v1", "[]"), "unidadeId", idsTodos)
    anexarArray(docsFinal, json.optJSONArray("documentos"))
    prefs.edit().putString("historico_documentos_v1", docsFinal.toString()).apply()

    val pagFinal = removerDoArrayPorCampo(prefs.getString(CHAVE_HISTORICO_PAGAMENTOS, "[]"), "unidadeId", idsTodos)
    anexarArray(pagFinal, json.optJSONArray("pagamentos"))
    prefs.edit().putString(CHAVE_HISTORICO_PAGAMENTOS, pagFinal.toString()).apply()

    val despesasFinal = removerDoArrayPorCampo(prefs.getString("despesas_v1", "[]"), "residencialId", setOf(residencialId))
    anexarArray(despesasFinal, json.optJSONArray("despesas"))
    prefs.edit().putString("despesas_v1", despesasFinal.toString()).apply()

    val contratosFinal = JSONArray()
    try {
        val arr = JSONArray(prefs.getString("contratos_encerrados_v1", "[]"))
        for (i in 0 until arr.length()) {
            val r = arr.optJSONObject(i) ?: continue
            val u = r.optJSONObject("unidade")
            if ((u?.optString("residencialId", RESIDENCIAL_LARA) ?: "") != residencialId) contratosFinal.put(r)
        }
    } catch (_: Exception) {}
    anexarArray(contratosFinal, json.optJSONArray("contratos_encerrados"))
    prefs.edit().putString("contratos_encerrados_v1", contratosFinal.toString()).apply()

    val contatosAtuais = try { JSONObject(prefs.getString(CHAVE_CONTATOS_LOCATARIO, "{}") ?: "{}") } catch (_: Exception) { JSONObject() }
    idsTodos.forEach { contatosAtuais.remove(it) }
    val contatosBackup = json.optJSONObject("contatos") ?: JSONObject()
    contatosBackup.keys().forEach { k -> contatosBackup.optJSONArray(k)?.let { contatosAtuais.put(k, it) } }
    prefs.edit().putString(CHAVE_CONTATOS_LOCATARIO, contatosAtuais.toString()).apply()

    prefs.edit().apply {
        putString(chaveDadosLocadorDe(residencialId), json.optString("proprietario", ""))
        putString(chaveClausulasDe(residencialId), json.optString("clausulas", ""))
        val nomeBackup = json.optString("residencial_nome", "")
        if (nomeBackup.isNotBlank()) {
            if (residencialId == RESIDENCIAL_LIMA) putString(PREF_NOME_RESIDENCIAL_LIMA, nomeBackup)
            else putString(PREF_NOME_RESIDENCIAL_PRINCIPAL, nomeBackup)
        }
        putString(PREF_RESIDENCIAL_ATIVO, residencialId)
        putBoolean(PREF_ONBOARDING_CONCLUIDO, true)
        putString(PREF_ULTIMO_BACKUP, dataHojeFormatada())
        apply()
    }
}

fun compartilharArquivoZip(context: Context, file: File) {
    try {
        val uri = FileProvider.getUriForFile(context, "${context.packageName}.fileprovider", file)
        val intent = Intent(Intent.ACTION_SEND).apply { type = "application/zip"; putExtra(Intent.EXTRA_STREAM, uri); addFlags(Intent.FLAG_GRANT_READ_URI_PERMISSION) }
        context.startActivity(Intent.createChooser(intent, "Enviar Backup via"))
    } catch (_: Exception) { Toast.makeText(context, "Erro ao compartilhar ZIP.", Toast.LENGTH_SHORT).show() }
}

private fun dataHojeFormatada(): String = SimpleDateFormat("dd/MM/yyyy", Locale("pt", "BR")).format(Date())
private fun criarArquivoTemporarioCamera(context: Context, unidadeId: String): File? {
    return try { val pasta = File(context.cacheDir, "camera_medidor").apply { mkdirs() }; val f = File(pasta, "temp_${unidadeId}_${System.currentTimeMillis()}.jpg"); f.createNewFile(); f } catch (_: Exception) { null }
}
private fun criarPdfDeImagens(
    context: Context,
    unidadeId: String,
    uris: List<Uri>
): Pair<String, String>? {
    return try {
        val pasta = File(context.filesDir, "documentos_pdf").apply { mkdirs() }
        val nome = "Contrato_Fotos_${unidadeId}_${System.currentTimeMillis()}.pdf"
        val destino = File(pasta, nome)
        val doc = PdfDocument()
        var pageNum = 1

        for (uri in uris) {
            val bytes = context.contentResolver.openInputStream(uri)?.use { it.readBytes() } ?: continue
            val original = BitmapFactory.decodeByteArray(bytes, 0, bytes.size) ?: continue

            val bmp = try {
                val exif = ExifInterface(ByteArrayInputStream(bytes))
                val graus = when (exif.getAttributeInt(ExifInterface.TAG_ORIENTATION, ExifInterface.ORIENTATION_NORMAL)) {
                    ExifInterface.ORIENTATION_ROTATE_90 -> 90f
                    ExifInterface.ORIENTATION_ROTATE_180 -> 180f
                    ExifInterface.ORIENTATION_ROTATE_270 -> 270f
                    else -> 0f
                }
                if (graus != 0f) {
                    val matriz = Matrix().apply { postRotate(graus) }
                    Bitmap.createBitmap(original, 0, 0, original.width, original.height, matriz, true).also {
                        if (it != original) original.recycle()
                    }
                } else {
                    original
                }
            } catch (_: Exception) {
                original
            }

            val page = doc.startPage(PdfDocument.PageInfo.Builder(595, 842, pageNum).create())
            val canvas = page.canvas
            val paint = Paint(Paint.FILTER_BITMAP_FLAG or Paint.ANTI_ALIAS_FLAG)
            val margem = 20f
            val areaW = 595f - (margem * 2)
            val areaH = 842f - (margem * 2)
            val scale = minOf(areaW / bmp.width, areaH / bmp.height)
            val newW = bmp.width * scale
            val newH = bmp.height * scale
            val left = (595f - newW) / 2f
            val top = (842f - newH) / 2f
            canvas.drawBitmap(bmp, Rect(0, 0, bmp.width, bmp.height), RectF(left, top, left + newW, top + newH), paint)
            doc.finishPage(page)
            bmp.recycle()
            pageNum++
        }

        FileOutputStream(destino).use { doc.writeTo(it) }
        doc.close()
        Pair(nome, destino.absolutePath)
    } catch (e: Exception) {
        e.printStackTrace()
        null
    }
}
fun salvarComprovante(context: Context, unidadeId: String, uri: Uri): String? {
    val mime = context.contentResolver.getType(uri)
    val pasta = File(context.filesDir, "documentos_pdf").apply { mkdirs() }
    val destino = File(pasta, "Comprovante_${unidadeId}_${System.currentTimeMillis()}.pdf")
    return try {
        if (mime == "application/pdf") {
            context.contentResolver.openInputStream(uri)?.use { input -> FileOutputStream(destino).use { output -> input.copyTo(output) } } ?: return null
            destino.absolutePath
        } else if (mime?.startsWith("image/") == true) {
            val bmp = context.contentResolver.openInputStream(uri)?.use { BitmapFactory.decodeStream(it) } ?: return null
            val doc = PdfDocument(); val pageInfo = PdfDocument.PageInfo.Builder(595, 842, 1).create(); val page = doc.startPage(pageInfo)
            val paint = Paint(Paint.FILTER_BITMAP_FLAG or Paint.ANTI_ALIAS_FLAG); val src = Rect(0, 0, bmp.width, bmp.height)
            val margem = 20f; val areaW = 595f - (margem * 2); val areaH = 842f - (margem * 2)
            val scale = minOf(areaW / bmp.width, areaH / bmp.height); val w = bmp.width * scale; val h = bmp.height * scale
            val left = (595 - w) / 2f; val top = (842 - h) / 2f
            page.canvas.drawBitmap(bmp, src, RectF(left, top, left + w, top + h), paint)
            doc.finishPage(page); FileOutputStream(destino).use { doc.writeTo(it) }; doc.close(); bmp.recycle(); destino.absolutePath
        } else null
    } catch (e: Exception) { e.printStackTrace(); null }
}
private fun carregarBitmapFotoCorrigido(caminho: String, maxDimensao: Int = 1280): Bitmap? {
    return try {
        val opts = BitmapFactory.Options().apply { inJustDecodeBounds = true }; BitmapFactory.decodeFile(caminho, opts)
        if (opts.outWidth <= 0 || opts.outHeight <= 0) return null
        var sample = 1; while ((opts.outWidth / sample) > maxDimensao || (opts.outHeight / sample) > maxDimensao) sample *= 2
        val bruto = BitmapFactory.decodeFile(caminho, BitmapFactory.Options().apply { inSampleSize = sample }) ?: return null
        val rot = try { val exif = ExifInterface(caminho); when (exif.getAttributeInt(ExifInterface.TAG_ORIENTATION, 1)) { 6 -> 90f; 3 -> 180f; 8 -> 270f; else -> 0f } } catch (_: Exception) { 0f }
        if (rot != 0f) { val m = Matrix().apply { postRotate(rot) }; val r = Bitmap.createBitmap(bruto, 0, 0, bruto.width, bruto.height, m, true); if (r != bruto) bruto.recycle(); r } else bruto
    } catch (_: Exception) { null }
}
private fun otimizarESalvarFotoMedidor(context: Context, unidadeId: String, origem: File): String? {
    return try {
        val bmp = carregarBitmapFotoCorrigido(origem.absolutePath, 1280) ?: return null
        val pasta = File(context.filesDir, "fotos_medidores").apply { mkdirs() }; val dest = File(pasta, "${unidadeId}_medidor_${System.currentTimeMillis()}.jpg")
        FileOutputStream(dest).use { bmp.compress(Bitmap.CompressFormat.JPEG, 86, it) }; bmp.recycle(); dest.absolutePath
    } catch (_: Exception) { null }
}
private fun salvarImagemMedidorDeUri(context: Context, unidadeId: String, uri: Uri): String? {
    return try { val temp = criarArquivoTemporarioCamera(context, unidadeId) ?: return null; context.contentResolver.openInputStream(uri)?.use { i -> FileOutputStream(temp).use { o -> i.copyTo(o) } }; val salvo = otimizarESalvarFotoMedidor(context, unidadeId, temp); temp.delete(); salvo } catch (_: Exception) { null }
}
private fun carregarBitmapDrawable(context: Context, nomeRecurso: String, residencialId: String): Bitmap? {
    if (nomeRecurso == "logo_residencial") {
        val customLogo = carregarBitmapImagemApp(context, "logo_doc", residencialId)
        if (customLogo != null) return customLogo
    }
    if (nomeRecurso == "assinatura_locador") {
        val customAssinatura = carregarBitmapImagemApp(context, "assinatura", residencialId)
        if (customAssinatura != null) return customAssinatura
    }
    val candidatos = listOf(nomeRecurso, "assinatura_locador", "assinatura").distinct()
    val nomeFinal = if (residencialId == RESIDENCIAL_LIMA) "${nomeRecurso}_lima" else nomeRecurso
    val listaFinal = listOf(nomeFinal) + candidatos
    for (nome in listaFinal) {
        try { val resId = context.resources.getIdentifier(nome, "drawable", context.packageName); if (resId != 0) { val b = BitmapFactory.decodeResource(context.resources, resId); if (b != null) return b } } catch (_: Exception) {}
    }
    return try { val f = File(context.filesDir, "$nomeFinal.png"); if (f.exists()) BitmapFactory.decodeFile(f.absolutePath) else null } catch (_: Exception) { null }
}
private fun calcularCRC16(payload: String): String {
    var crc = 0xFFFF
    for (b in payload.toByteArray()) { crc = crc xor (b.toInt() and 0xFF shl 8); for (i in 0 until 8) { crc = if ((crc and 0x8000) != 0) (crc shl 1) xor 0x1021 else crc shl 1; crc = crc and 0xFFFF } }
    return String.format("%04X", crc)
}
fun gerarPayloadPix(chavePix: String, nomeRecebedor: String, cidade: String, valor: Double, txid: String = "***"): String {
    val chave = chavePix.split("-")[0].trim().replace(Regex("[^a-zA-Z0-9@.\\-]"), "")
    val n = nomeRecebedor.uppercase().replace(Regex("[^A-Z0-9 ]"), "").take(25)
    val c = cidade.uppercase().replace(Regex("[^A-Z0-9 ]"), "").take(15)
    val v = String.format(Locale.US, "%.2f", valor)
    fun campo(id: String, valorCampo: String) = id + String.format("%02d", valorCampo.length) + valorCampo
    val t = txid.replace(Regex("[^a-zA-Z0-9]"), "").take(25).ifBlank { "***" }
    val payload = campo("00", "01") + campo("26", campo("00", "BR.GOV.BCB.PIX") + campo("01", chave)) + campo("52", "0000") + campo("53", "986") + campo("54", v) + campo("58", "BR") + campo("59", n) + campo("60", c) + campo("62", campo("05", t)) + "6304"
    return payload + calcularCRC16(payload)
}
fun gerarQrCodeBitmap(payload: String, tamanho: Int = 512): Bitmap? {
    return try {
        val bitMatrix = QRCodeWriter().encode(payload, BarcodeFormat.QR_CODE, tamanho, tamanho, mapOf(EncodeHintType.MARGIN to 1, EncodeHintType.CHARACTER_SET to "UTF-8"))
        val bmp = Bitmap.createBitmap(tamanho, tamanho, Bitmap.Config.RGB_565)
        for (x in 0 until tamanho) for (y in 0 until tamanho) bmp.setPixel(x, y, if (bitMatrix.get(x, y)) Color.BLACK else Color.WHITE)
        bmp
    } catch (_: Exception) { null }
}
private fun desenharAssinatura(canvas: Canvas, bmp: Bitmap?, left: Float, top: Float, largura: Float, altura: Float, paint: Paint) {
    if (bmp == null) return
    val w = bmp.width; val h = bmp.height
    if (w <= 0 || h <= 0) return
    val escala = minOf(largura / w, altura / h); val lw = w * escala; val lh = h * escala
    val x0 = left + (largura - lw) / 2f; val y0 = top + (altura - lh) / 2f
    canvas.drawBitmap(bmp, null, RectF(x0, y0, x0 + lw, y0 + lh), paint)
}
private fun desenharLogoNoTopoPdf(canvas: Canvas, bmp: Bitmap?, left: Float, top: Float, largura: Float, alturaMaxima: Float, paint: Paint): Float {
    if (bmp == null) return top
    val w = bmp.width; val h = bmp.height
    if (w <= 0 || h <= 0) return top
    val rectFundo = RectF(left, top, left + largura, top + alturaMaxima)
    val corFundo = bmp.getPixel(w / 2, 1)
    val pFundo = Paint().apply { color = corFundo; style = Paint.Style.FILL; isAntiAlias = true }
    canvas.drawRoundRect(rectFundo, 4f, 4f, pFundo)
    val escala = minOf(largura / w, alturaMaxima / h); val lw = w * escala; val lh = h * escala
    val x0 = left + (largura - lw) / 2f; val y0 = top + (alturaMaxima - lh) / 2f
    canvas.drawBitmap(bmp, null, RectF(x0, y0, x0 + lw, y0 + lh), paint)
    return top + alturaMaxima + 10f
}
private fun desenharQrCodePixNaFatura(canvas: Canvas, doc: DadosDocumentoGerado, context: Context, left: Float, right: Float, yTopo: Float, yLimiteRodape: Float, pTexto: Paint, pBold: Paint, pBorda: Paint, pFundo: Paint, pImg: Paint): Float {
    val largura = right - left; val chavePix = doc.chavePixFatura.ifBlank { doc.unidade.chavePix }
    if (chavePix.isBlank()) return yTopo
    val payload = gerarPayloadPix(chavePix, obterNomeLocador(context, doc.unidade.residencialId), "MACEIO", doc.valorTotal, "${doc.unidade.imovel}_${doc.referencia}")
    val qrBmp = gerarQrCodeBitmap(payload, 512) ?: return yTopo
    val tamanhoQr = 112f; val alturaCaixa = tamanhoQr + 36f
    if (yTopo + alturaCaixa > yLimiteRodape) return yTopo
    val caixa = RectF(left, yTopo, right, yTopo + alturaCaixa)
    canvas.drawRoundRect(caixa, 8f, 8f, pFundo); canvas.drawRoundRect(caixa, 8f, 8f, pBorda)
    val xQr = left + 10f; val yQr = yTopo + (alturaCaixa - tamanhoQr) / 2f
    canvas.drawBitmap(qrBmp, null, RectF(xQr, yQr, xQr + tamanhoQr, yQr + tamanhoQr), pImg)
    val xTexto = xQr + tamanhoQr + 12f; val maxLarguraTexto = right - xTexto - 10f
    var yTxt = yTopo + 18f; canvas.drawText("PAGUE COM QR CODE PIX", xTexto, yTxt, pBold); yTxt += 15f
    canvas.drawText("Valor: ${formatarMoeda(doc.valorTotal)}", xTexto, yTxt, pBold); yTxt += 15f
    val chaveLimpa = chavePix.split("-")[0].trim()
    val chaveExibida = if (pTexto.measureText("Chave: $chaveLimpa") <= maxLarguraTexto) "Chave: $chaveLimpa" else "Chave: ${chaveLimpa.take(22)}..."
    canvas.drawText(chaveExibida, xTexto, yTxt, pTexto); yTxt += 14f
    canvas.drawText("Escaneie no app do seu banco", xTexto, yTxt, pTexto)
    return yTopo + alturaCaixa + 8f
}
private fun desenharFotoMedidorNoPdf(canvas: Canvas, caminhoFoto: String, left: Float, right: Float, yTopo: Float, yLimiteRodape: Float, pBold: Paint, pBorda: Paint, pFundo: Paint, pImg: Paint): Float {
    if (caminhoFoto.isBlank()) return yTopo; val arq = File(caminhoFoto); if (!arq.exists()) return yTopo
    val espacoDisponivel = yLimiteRodape - yTopo
    if (espacoDisponivel < 85f) return yTopo
    val bmp = carregarBitmapFotoCorrigido(arq.absolutePath, 1024) ?: return yTopo
    val largura = right - left; val alturaCaixa = minOf(155f, espacoDisponivel - 4f)
    val caixa = RectF(left, yTopo, right, yTopo + alturaCaixa)
    canvas.drawRoundRect(caixa, 8f, 8f, pFundo); canvas.drawRoundRect(caixa, 8f, 8f, pBorda)
    canvas.drawText("Comprovante do medidor", left + 10f, yTopo + 15f, pBold)
    val topoImg = yTopo + 21f; val altImg = alturaCaixa - 27f; val largImg = largura - 20f
    val escala = minOf(largImg / bmp.width, altImg / bmp.height); val wFinal = bmp.width * escala; val hFinal = bmp.height * escala
    val xFinal = left + 10f + (largImg - wFinal) / 2f; val yFinal = topoImg + (altImg - hFinal) / 2f
    canvas.drawBitmap(bmp, null, RectF(xFinal, yFinal, xFinal + wFinal, yFinal + hFinal), pImg)
    return yTopo + alturaCaixa + 6f
}

fun gerarPdfNoModelo(context: Context, doc: DadosDocumentoGerado): File? {
    return try {
        val pasta = File(context.filesDir, "documentos_pdf").apply { mkdirs() }
        val nomeUnidade = doc.unidade.imovel.replace(Regex("[^a-zA-Z0-9_-]"), "_")
        val refLimpa = doc.referencia.replace(Regex("[^a-zA-Z0-9_-]"), "_")
        val arq = File(pasta, "${doc.tipo}_${nomeUnidade}_${refLimpa}.pdf")
        val pdf = PdfDocument(); val pageInfo = PdfDocument.PageInfo.Builder(595, 842, 1).create(); val page = pdf.startPage(pageInfo)
        val canvas = page.canvas
        val pTitulo = Paint().apply { color = Color.parseColor("#1B3B2B"); textSize = 15f; isFakeBoldText = true; isAntiAlias = true }
        val pSub = Paint().apply { color = Color.parseColor("#4A6356"); textSize = 11f; isFakeBoldText = true; isAntiAlias = true }
        val pSecao = Paint().apply { color = Color.parseColor("#2B3A32"); textSize = 11f; isFakeBoldText = true; isAntiAlias = true }
        val pTexto = Paint().apply { color = Color.parseColor("#1A1A1A"); textSize = 10f; isAntiAlias = true }
        val pBold = Paint().apply { color = Color.parseColor("#111111"); textSize = 10.5f; isFakeBoldText = true; isAntiAlias = true }
        val pTotal = Paint().apply { color = Color.parseColor("#1B3B2B"); textSize = 13f; isFakeBoldText = true; isAntiAlias = true }
        val pBorda = Paint().apply { color = Color.parseColor("#4A8562"); style = Paint.Style.STROKE; strokeWidth = 1.2f; isAntiAlias = true }
        val pFundo = Paint().apply { color = Color.parseColor("#E6F2EA"); style = Paint.Style.FILL; isAntiAlias = true }
        val pFundoTotal = Paint().apply { color = Color.parseColor("#D8EED9"); style = Paint.Style.FILL; isAntiAlias = true }
        val pImg = Paint(Paint.FILTER_BITMAP_FLAG or Paint.ANTI_ALIAS_FLAG)
        val left = 44f; val right = 551f; val larg = right - left; var y = 32f
        val bmpLogo = carregarBitmapDrawable(context, "logo_residencial", doc.unidade.residencialId)
        y = desenharLogoNoTopoPdf(canvas, bmpLogo, left, y, larg, 84f, pImg)
        val ehFatura = doc.tipo == "FATURA"
        canvas.drawText(if (ehFatura) "FATURA DE ALUGUEL E CONSUMO" else "RECIBO DE PAGAMENTO DE ALUGUEL", left, y, pTitulo); y += 16f
        canvas.drawText(doc.unidade.condominio, left, y, pSub); y += 6f; canvas.drawLine(left, y, right, y, pBorda); y += 12f
        val cardDados = RectF(left, y, right, y + 74f)
        canvas.drawRoundRect(cardDados, 8f, 8f, pFundo); canvas.drawRoundRect(cardDados, 8f, 8f, pBorda)
        var yd = y + 17f; canvas.drawText("Imóvel: ${doc.unidade.imovel}", left + 12f, yd, pBold); canvas.drawText("Referência: ${doc.referencia}", left + 275f, yd, pBold); yd += 16f
        canvas.drawText("Locatário: ${doc.unidade.locatario}", left + 12f, yd, pTexto); yd += 16f
        canvas.drawText("CPF: ${doc.unidade.cpf}", left + 12f, yd, pTexto)
        if (ehFatura) canvas.drawText("Vencimento: ${doc.unidade.vencimentoTexto}", left + 275f, yd, pBold) else canvas.drawText("Emissão: ${doc.dataEmissaoRecibo.ifBlank { dataHojeFormatada() }}", left + 275f, yd, pBold)
        yd += 16f
        if (ehFatura) canvas.drawText("Chave Pix: ${doc.chavePixFatura.ifBlank { doc.unidade.chavePix }}", left + 12f, yd, pTexto)
        y += 84f
        if (ehFatura) {
            if (!doc.energiaFixa) {
                val cardMed = RectF(left, y, right, y + 54f)
                canvas.drawRoundRect(cardMed, 8f, 8f, pFundo); canvas.drawRoundRect(cardMed, 8f, 8f, pBorda)
                var ym = y + 17f; canvas.drawText("MEDIÇÃO DE ENERGIA (KW/H)", left + 12f, ym, pSecao); ym += 17f
                canvas.drawText("Leitura Anterior: ${formatarNumero(doc.leituraAnterior)} Kw/h", left + 12f, ym, pTexto); canvas.drawText("Leitura Atual: ${formatarNumero(doc.leituraAtual)} Kw/h", left + 205f, ym, pTexto); canvas.drawText("Consumo: ${formatarNumero(doc.consumoEnergia)} Kw/h", left + 395f, ym, pBold); y += 64f
            }
            val cardItens = RectF(left, y, right, y + 84f)
            canvas.drawRoundRect(cardItens, 8f, 8f, pFundo); canvas.drawRoundRect(cardItens, 8f, 8f, pBorda)
            var yi = y + 17f; canvas.drawText("DISCRIMINAÇÃO DE VALORES", left + 12f, yi, pSecao); yi += 18f
            canvas.drawText("Aluguel", left + 12f, yi, pTexto); canvas.drawText(formatarMoeda(doc.totalAluguel), right - 12f - pBold.measureText(formatarMoeda(doc.totalAluguel)), yi, pBold); yi += 17f
            canvas.drawText("Água", left + 12f, yi, pTexto); canvas.drawText(formatarMoeda(doc.totalAgua), right - 12f - pBold.measureText(formatarMoeda(doc.totalAgua)), yi, pBold); yi += 17f
            val descEnergia = if (doc.energiaFixa) "Energia" else "Energia (${formatarNumero(doc.consumoEnergia)} Kw/h x ${formatarMoeda(doc.tarifaEnergiaUnitaria)})"
            canvas.drawText(descEnergia, left + 12f, yi, pTexto); canvas.drawText(formatarMoeda(doc.totalEnergia), right - 12f - pBold.measureText(formatarMoeda(doc.totalEnergia)), yi, pBold); y += 94f
        } else {
            val cardRec = RectF(left, y, right, y + 114f)
            canvas.drawRoundRect(cardRec, 8f, 8f, pFundo); canvas.drawRoundRect(cardRec, 8f, 8f, pBorda)
            var yr = y + 18f; canvas.drawText("DECLARAÇÃO DE RECEBIMENTO", left + 12f, yr, pSecao); yr += 18f
            canvas.drawText("Recebi de ${doc.unidade.locatario}, CPF: ${doc.unidade.cpf},", left + 12f, yr, pTexto); yr += 16f
            if (doc.ehReciboCaucao) {
                canvas.drawText("Locatário da \"${doc.unidade.imovel}\", referente a Aluguel Caução.", left + 12f, yr, pTexto); yr += 16f
                canvas.drawText("Aluguel Caução: ${formatarMoeda(doc.valorTotal)}", left + 12f, yr, pBold)
            } else {
                canvas.drawText("Locatário da \"${doc.unidade.imovel}\", referente à ${doc.referencia}:", left + 12f, yr, pTexto); yr += 16f
                canvas.drawText("Aluguel: ${formatarMoeda(doc.totalAluguel)}   |   Água: ${formatarMoeda(doc.totalAgua)}   |   Energia: ${formatarMoeda(doc.totalEnergia)}", left + 12f, yr, pTexto)
            }
            y += 124f
        }
        val cardTot = RectF(left, y, right, y + 36f)
        canvas.drawRoundRect(cardTot, 8f, 8f, pFundoTotal); canvas.drawRoundRect(cardTot, 8f, 8f, pBorda)
        val txtTot = formatarMoeda(doc.valorTotal); canvas.drawText("VALOR TOTAL", left + 14f, y + 23f, pTotal); canvas.drawText(txtTot, right - 14f - pTotal.measureText(txtTot), y + 23f, pTotal); y += 44f
        val yLimiteRodape = if (ehFatura) 795f else 665f
        if (ehFatura && doc.mostrarQrCode) y = desenharQrCodePixNaFatura(canvas, doc, context, left, right, y, yLimiteRodape, pTexto, pBold, pBorda, pFundo, pImg)
        if (ehFatura && doc.caminhoFotoMedidor.isNotBlank()) y = desenharFotoMedidorNoPdf(canvas, doc.caminhoFotoMedidor, left, right, y, yLimiteRodape, pBold, pBorda, pFundo, pImg)
        if (!ehFatura) {
            val yAss = maxOf(y + 10f, 680f); val bmpAss = carregarBitmapDrawable(context, "assinatura_locador", doc.unidade.residencialId)
            if (bmpAss != null) desenharAssinatura(canvas, bmpAss, left + 135f, yAss - 26f, 230f, 44f, pImg)
            canvas.drawLine(left + 120f, yAss + 20f, right - 120f, yAss + 20f, pBorda)
            val nomeLoc = obterNomeLocador(context, doc.unidade.residencialId); val cpfLoc = obterCpfLocador(context, doc.unidade.residencialId); val linhaLoc = "$nomeLoc - Locador (CPF: $cpfLoc)"
            canvas.drawText(linhaLoc, (595f - pBold.measureText(linhaLoc)) / 2f, yAss + 36f, pBold)
            val dataEmissao = doc.dataEmissaoRecibo.ifBlank { dataHojeFormatada() }; val linhaData = "Data de emissão: $dataEmissao"
            canvas.drawText(linhaData, (595f - pTexto.measureText(linhaData)) / 2f, yAss + 52f, pTexto)
        }
        pdf.finishPage(page); FileOutputStream(arq).use { pdf.writeTo(it) }; pdf.close(); arq
    } catch (e: Exception) { e.printStackTrace(); null }
}

@Composable
fun DialogObraAtiva(onDismiss: () -> Unit) {
    val context = LocalContext.current
    val prefsObra = remember { context.getSharedPreferences(PREFS_OBRA, Context.MODE_PRIVATE) }
    var abaSelecionada by remember { mutableStateOf(0) }
    var servicos by remember { mutableStateOf(carregarServicosObra(prefsObra)) }
    var notasFiscais by remember { mutableStateOf(carregarNotasFiscaisObra(prefsObra)) }
    var mostrarFormServico by remember { mutableStateOf(false) }
    var servicoEditando by remember { mutableStateOf<ServicoMaoDeObra?>(null) }
    var mostrarFormNota by remember { mutableStateOf(false) }
    var tituloNotaTemp by remember { mutableStateOf("") }
    var uriNotaTemp by remember { mutableStateOf<Uri?>(null) }
    var nomeArquivoNotaTemp by remember { mutableStateOf("") }
    val launcherPdfNota = rememberLauncherForActivityResult(ActivityResultContracts.OpenDocument()) { uri -> if (uri != null) { uriNotaTemp = uri; nomeArquivoNotaTemp = obterNomeArquivo(context, uri) ?: "nota_fiscal.pdf" } }
    AlertDialog(onDismissRequest = onDismiss, title = { Text("🏗️ Obra ativa", fontWeight = FontWeight.Bold) }, text = {
        Column(Modifier.fillMaxWidth().heightIn(max = 500.dp)) {
            TabRow(selectedTabIndex = abaSelecionada) { Tab(abaSelecionada == 0, { abaSelecionada = 0 }, text = { Text("Mão de obra", maxLines = 1, softWrap = false, overflow = TextOverflow.Ellipsis) }); Tab(abaSelecionada == 1, { abaSelecionada = 1 }, text = { Text("Notas fiscais", maxLines = 1, softWrap = false, overflow = TextOverflow.Ellipsis) }) }
            Spacer(Modifier.height(10.dp))
            if (abaSelecionada == 0) {
                Button({ servicoEditando = null; mostrarFormServico = true }, Modifier.fillMaxWidth()) { Text("+ Novo serviço") }
                Spacer(Modifier.height(8.dp))
                if (servicos.isEmpty()) Box(Modifier.fillMaxWidth().padding(24.dp), contentAlignment = Alignment.Center) { Text("Nenhum serviço.") }
                else LazyColumn(Modifier.fillMaxWidth().weight(1f), verticalArrangement = Arrangement.spacedBy(8.dp)) {
                    items(servicos, key = { it.id }) { s ->
                        OutlinedCard(Modifier.fillMaxWidth()) { Column(Modifier.padding(10.dp), verticalArrangement = Arrangement.spacedBy(4.dp)) {
                            Row(Modifier.fillMaxWidth(), horizontalArrangement = Arrangement.SpaceBetween) { Text(s.tipo, fontWeight = FontWeight.Bold); Text(s.data, style = MaterialTheme.typography.bodySmall) }
                            Text("Responsável: ${s.responsavel}", style = MaterialTheme.typography.bodySmall); Text("Valor: ${s.valor} • Pagamento: ${s.formaPagamento}", style = MaterialTheme.typography.bodySmall)
                            Row(Modifier.fillMaxWidth(), horizontalArrangement = Arrangement.End) { TextButton({ servicoEditando = s; mostrarFormServico = true }) { Text("Editar") }; TextButton({ servicos = servicos.filterNot { it.id == s.id }; salvarServicosObra(prefsObra, servicos) }) { Text("Excluir", color = MaterialTheme.colorScheme.error) } }
                        } }
                    }
                }
            } else {
                Button({ tituloNotaTemp = ""; uriNotaTemp = null; nomeArquivoNotaTemp = ""; mostrarFormNota = true }, Modifier.fillMaxWidth()) { Text("+ Adicionar nota fiscal") }
                Spacer(Modifier.height(8.dp))
                if (notasFiscais.isEmpty()) Box(Modifier.fillMaxWidth().padding(24.dp), contentAlignment = Alignment.Center) { Text("Nenhuma nota fiscal.") }
                else LazyColumn(Modifier.fillMaxWidth().weight(1f), verticalArrangement = Arrangement.spacedBy(8.dp)) {
                    items(notasFiscais, key = { it.id }) { n ->
                        val existe = n.caminhoPdf.isNotBlank() && File(n.caminhoPdf).exists()
                        OutlinedCard(Modifier.fillMaxWidth()) { Column(Modifier.padding(10.dp), verticalArrangement = Arrangement.spacedBy(6.dp)) {
                            Text(n.titulo.ifBlank { "Nota fiscal" }, fontWeight = FontWeight.Bold)
                            Row(Modifier.fillMaxWidth(), horizontalArrangement = Arrangement.SpaceBetween) {
                                TextButton({ if (existe) File(n.caminhoPdf).delete(); notasFiscais = notasFiscais.filterNot { it.id == n.id }; salvarNotasFiscaisObra(prefsObra, notasFiscais) }) { Text("Excluir", color = MaterialTheme.colorScheme.error) }
                                Row { TextButton({ if (existe) abrirPdfComFileProvider(context, n.caminhoPdf, "Visualizar nota") else Toast.makeText(context, "Arquivo indisponível.", Toast.LENGTH_SHORT).show() }) { Text("Visualizar") }; TextButton({ if (existe) baixarArquivoPdfParaDownloads(context, File(n.caminhoPdf), "${n.titulo.ifBlank { "Nota_Fiscal" }}.pdf") else Toast.makeText(context, "Arquivo indisponível.", Toast.LENGTH_SHORT).show() }) { Text("Baixar PDF") } }
                            }
                        } }
                    }
                }
            }
        }
    }, confirmButton = { TextButton(onDismiss) { Text("Fechar") } })
    if (mostrarFormServico) {
        var data by remember(servicoEditando) { mutableStateOf(servicoEditando?.data ?: dataHojeFormatada()) }; var tipo by remember(servicoEditando) { mutableStateOf(servicoEditando?.tipo ?: "") }
        var responsavel by remember(servicoEditando) { mutableStateOf(servicoEditando?.responsavel ?: "") }; var valor by remember(servicoEditando) { mutableStateOf(servicoEditando?.valor ?: "") }
        var formaPagamento by remember(servicoEditando) { mutableStateOf(servicoEditando?.formaPagamento ?: "") }
        AlertDialog(onDismissRequest = { mostrarFormServico = false }, title = { Text(if (servicoEditando == null) "Novo serviço" else "Editar serviço") }, text = {
            Column(verticalArrangement = Arrangement.spacedBy(8.dp)) {
                OutlinedTextField(data, { data = it }, label = { Text("Data") }, singleLine = true); OutlinedTextField(tipo, { tipo = it }, label = { Text("Tipo") }, singleLine = true)
                OutlinedTextField(responsavel, { responsavel = it }, label = { Text("Responsável") }, singleLine = true); OutlinedTextField(valor, { valor = it }, label = { Text("Valor") }, singleLine = true)
                OutlinedTextField(formaPagamento, { formaPagamento = it }, label = { Text("Forma de pagamento") }, singleLine = true)
            }
        }, confirmButton = { Button({ if (tipo.isNotBlank() && responsavel.isNotBlank()) { val item = ServicoMaoDeObra(servicoEditando?.id ?: System.currentTimeMillis(), data.trim().ifBlank { dataHojeFormatada() }, tipo.trim(), responsavel.trim(), valor.trim(), formaPagamento.trim()); servicos = if (servicoEditando == null) listOf(item) + servicos else servicos.map { if (it.id == item.id) item else it }; salvarServicosObra(prefsObra, servicos); mostrarFormServico = false } }) { Text("Salvar") } }, dismissButton = { TextButton({ mostrarFormServico = false }) { Text("Cancelar") } })
    }
    if (mostrarFormNota) {
        AlertDialog(onDismissRequest = { mostrarFormNota = false }, title = { Text("Adicionar nota fiscal") }, text = {
            Column(verticalArrangement = Arrangement.spacedBy(8.dp)) {
                OutlinedTextField(tituloNotaTemp, { tituloNotaTemp = it }, label = { Text("Título da nota") }, singleLine = true)
                OutlinedButton({ launcherPdfNota.launch(arrayOf("application/pdf")) }, Modifier.fillMaxWidth()) { Text(if (nomeArquivoNotaTemp.isNotBlank()) "PDF: $nomeArquivoNotaTemp" else "Selecionar PDF") }
            }
        }, confirmButton = { Button({ val uri = uriNotaTemp; if (uri != null) { val salvo = salvarPdfNotaFiscal(context, uri); if (salvo != null) { notasFiscais = listOf(NotaFiscal(titulo = tituloNotaTemp.trim().ifBlank { nomeArquivoNotaTemp.removeSuffix(".pdf") }, caminhoPdf = salvo)) + notasFiscais; salvarNotasFiscaisObra(prefsObra, notasFiscais); mostrarFormNota = false; Toast.makeText(context, "Nota salva!", Toast.LENGTH_SHORT).show() } else Toast.makeText(context, "Erro ao salvar PDF.", Toast.LENGTH_SHORT).show() } else Toast.makeText(context, "Selecione um PDF.", Toast.LENGTH_SHORT).show() }) { Text("Salvar") } }, dismissButton = { TextButton({ mostrarFormNota = false }) { Text("Cancelar") } })
    }
}

private fun carregarServicosObra(prefsObra: android.content.SharedPreferences): List<ServicoMaoDeObra> = try { val arr = JSONArray(prefsObra.getString(CHAVE_SERVICOS, "[]") ?: "[]"); (0 until arr.length()).map { val o = arr.getJSONObject(it); ServicoMaoDeObra(o.optLong("id"), o.optString("data"), o.optString("tipo"), o.optString("responsavel"), o.optString("valor"), o.optString("formaPagamento")) } } catch (_: Exception) { emptyList() }
private fun salvarServicosObra(prefsObra: android.content.SharedPreferences, lista: List<ServicoMaoDeObra>) { val arr = JSONArray(); lista.forEach { arr.put(JSONObject().apply { put("id", it.id); put("data", it.data); put("tipo", it.tipo); put("responsavel", it.responsavel); put("valor", it.valor); put("formaPagamento", it.formaPagamento) }) }; prefsObra.edit().putString(CHAVE_SERVICOS, arr.toString()).apply() }
private fun carregarNotasFiscaisObra(prefsObra: android.content.SharedPreferences): List<NotaFiscal> = try { val arr = JSONArray(prefsObra.getString(CHAVE_NOTAS_FISCAIS, "[]") ?: "[]"); (0 until arr.length()).map { val o = arr.getJSONObject(it); NotaFiscal(o.optString("id"), o.optString("titulo"), o.optString("caminhoPdf")) } } catch (_: Exception) { emptyList() }
private fun salvarNotasFiscaisObra(prefsObra: android.content.SharedPreferences, lista: List<NotaFiscal>) { val arr = JSONArray(); lista.forEach { arr.put(JSONObject().apply { put("id", it.id); put("titulo", it.titulo); put("caminhoPdf", it.caminhoPdf) }) }; prefsObra.edit().putString(CHAVE_NOTAS_FISCAIS, arr.toString()).apply() }
private fun salvarPdfNotaFiscal(context: Context, uri: Uri): String? {
    return try {
        val pasta = File(context.filesDir, "notas_fiscais").apply { mkdirs() }
        val dest = File(pasta, "Nota_${System.currentTimeMillis()}.pdf")
        context.contentResolver.openInputStream(uri)?.use { i ->
            FileOutputStream(dest).use { o -> i.copyTo(o) }
        } ?: return null
        dest.absolutePath
    } catch (_: Exception) {
        null
    }
}

private fun salvarPdfContrato(context: Context, unidadeId: String, uri: Uri): Pair<String, String>? {
    return try {
        val nome = obterNomeArquivo(context, uri) ?: "Contrato_${unidadeId}.pdf"
        val pasta = File(context.filesDir, "contratos").apply { mkdirs() }
        val dest = File(pasta, "${unidadeId}_${nome}")
        context.contentResolver.openInputStream(uri)?.use { i ->
            FileOutputStream(dest).use { o -> i.copyTo(o) }
        } ?: return null
        Pair(nome, dest.absolutePath)
    } catch (_: Exception) {
        null
    }
}

private fun obterNomeArquivo(context: Context, uri: Uri): String? { var nome: String? = null; if (uri.scheme == "content") context.contentResolver.query(uri, null, null, null, null)?.use { if (it.moveToFirst()) { val idx = it.getColumnIndex(OpenableColumns.DISPLAY_NAME); if (idx >= 0) nome = it.getString(idx) } }; return nome ?: uri.lastPathSegment }
fun abrirPdfComFileProvider(context: Context, caminhoPdf: String, tituloChooser: String) { val arq = File(caminhoPdf); if (!arq.exists()) { Toast.makeText(context, "PDF não encontrado.", Toast.LENGTH_SHORT).show(); return }; try { val uri = FileProvider.getUriForFile(context, "${context.packageName}.fileprovider", arq); val intent = Intent(Intent.ACTION_VIEW).apply { setDataAndType(uri, "application/pdf"); addFlags(Intent.FLAG_GRANT_READ_URI_PERMISSION) }; context.startActivity(Intent.createChooser(intent, tituloChooser)) } catch (_: Exception) { Toast.makeText(context, "Instale um leitor de PDF.", Toast.LENGTH_LONG).show() } }
fun compartilharPdfComFileProvider(context: Context, arquivoPdf: File) { if (!arquivoPdf.exists()) { Toast.makeText(context, "PDF não encontrado.", Toast.LENGTH_SHORT).show(); return }; try { val uri = FileProvider.getUriForFile(context, "${context.packageName}.fileprovider", arquivoPdf); val intent = Intent(Intent.ACTION_SEND).apply { type = "application/pdf"; putExtra(Intent.EXTRA_STREAM, uri); addFlags(Intent.FLAG_GRANT_READ_URI_PERMISSION) }; context.startActivity(Intent.createChooser(intent, "Enviar PDF via")) } catch (_: Exception) { Toast.makeText(context, "Erro ao compartilhar PDF.", Toast.LENGTH_SHORT).show() } }
fun baixarContratoParaDownloads(context: Context, unidade: UnidadeResidencial) { if (unidade.caminhoContratoPdf.isBlank()) { Toast.makeText(context, "Nenhum contrato anexado.", Toast.LENGTH_SHORT).show(); return }; val origem = File(unidade.caminhoContratoPdf); if (!origem.exists()) { Toast.makeText(context, "Arquivo de contrato não encontrado.", Toast.LENGTH_SHORT).show(); return }; val nomePadrao = if (unidade.nomeArquivoContrato.isNotBlank()) unidade.nomeArquivoContrato else "Contrato_${unidade.imovel.replace(" ", "_")}.pdf"; baixarArquivoPdfParaDownloads(context, origem, nomePadrao) }
fun baixarArquivoPdfParaDownloads(context: Context, origem: File, nomeArquivo: String) {
    if (!origem.exists()) { Toast.makeText(context, "Arquivo não encontrado.", Toast.LENGTH_SHORT).show(); return }
    val nomeLimpo = if (nomeArquivo.lowercase().endsWith(".pdf")) nomeArquivo else "$nomeArquivo.pdf"
    try {
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.Q) {
            val resolver = context.contentResolver
            val values = ContentValues().apply { put(MediaStore.Downloads.DISPLAY_NAME, nomeLimpo); put(MediaStore.Downloads.MIME_TYPE, "application/pdf"); put(MediaStore.Downloads.RELATIVE_PATH, Environment.DIRECTORY_DOWNLOADS); put(MediaStore.Downloads.IS_PENDING, 1) }
            val uri = resolver.insert(MediaStore.Downloads.EXTERNAL_CONTENT_URI, values) ?: throw IOException("Falha ao criar registro em Downloads")
            resolver.openOutputStream(uri)?.use { out -> origem.inputStream().use { it.copyTo(out) } } ?: throw IOException("Falha ao abrir stream de escrita")
            values.clear(); values.put(MediaStore.Downloads.IS_PENDING, 0); resolver.update(uri, values, null, null)
            Toast.makeText(context, "Baixado em Downloads: $nomeLimpo", Toast.LENGTH_LONG).show()
        } else {
            @Suppress("DEPRECATION") val pastaDownloads = Environment.getExternalStoragePublicDirectory(Environment.DIRECTORY_DOWNLOADS); pastaDownloads.mkdirs()
            val destino = File(pastaDownloads, nomeLimpo); origem.copyTo(destino, overwrite = true)
            Toast.makeText(context, "Baixado em Downloads: ${destino.name}", Toast.LENGTH_LONG).show()
        }
    } catch (e: Exception) { e.printStackTrace(); Toast.makeText(context, "Erro ao baixar PDF: ${e.message}", Toast.LENGTH_LONG).show() }
}

private const val PASTA_EXTRAS_PDF_TEMP = "extras_pdf_temp"

private fun pastaExtrasPdfTemp(context: Context): File =
    File(context.cacheDir, PASTA_EXTRAS_PDF_TEMP).apply { mkdirs() }

fun limparExtrasPdfTemporarios(context: Context) {
    try {
        pastaExtrasPdfTemp(context).deleteRecursively()
    } catch (_: Exception) {
    }
}

fun gerarPdfDeImagensTemp(context: Context, uris: List<Uri>): File? {
    if (uris.isEmpty()) return null
    return try {
        val destino = File(pastaExtrasPdfTemp(context), "Imagens_${System.currentTimeMillis()}.pdf")
        val doc = PdfDocument()
        val largura = 595
        val altura = 842
        val margem = 24f
        val areaW = largura - margem * 2
        val areaH = altura - margem * 2
        val paint = Paint(Paint.FILTER_BITMAP_FLAG or Paint.ANTI_ALIAS_FLAG)
        var pageNum = 1

        for (uri in uris) {
            val tempImg = File(pastaExtrasPdfTemp(context), "img_${pageNum}_${System.currentTimeMillis()}")
            context.contentResolver.openInputStream(uri)?.use { i ->
                FileOutputStream(tempImg).use { o -> i.copyTo(o) }
            } ?: continue

            val bmp = carregarBitmapFotoCorrigido(tempImg.absolutePath, 1600)
            tempImg.delete()
            if (bmp == null || bmp.width <= 0 || bmp.height <= 0) continue

            val page = doc.startPage(PdfDocument.PageInfo.Builder(largura, altura, pageNum).create())
            val canvas = page.canvas
            val escala = minOf(areaW / bmp.width, areaH / bmp.height)
            val w = bmp.width * escala
            val h = bmp.height * escala
            val left = (largura - w) / 2f
            val top = (altura - h) / 2f
            canvas.drawBitmap(bmp, Rect(0, 0, bmp.width, bmp.height), RectF(left, top, left + w, top + h), paint)
            doc.finishPage(page)
            bmp.recycle()
            pageNum++
        }

        if (pageNum == 1) {
            doc.close()
            destino.delete()
            return null
        }

        FileOutputStream(destino).use { doc.writeTo(it) }
        doc.close()
        destino
    } catch (e: Exception) {
        e.printStackTrace()
        null
    }
}

fun juntarPdfsTemp(context: Context, uris: List<Uri>): File? {
    if (uris.size < 2) return null
    return try {
        val destino = File(pastaExtrasPdfTemp(context), "Mesclado_${System.currentTimeMillis()}.pdf")
        val saida = PdfDocument()
        var paginaSaida = 1

        for ((idx, uri) in uris.withIndex()) {
            val origemTemp = File(pastaExtrasPdfTemp(context), "src_${idx}_${System.currentTimeMillis()}.pdf")
            context.contentResolver.openInputStream(uri)?.use { i ->
                FileOutputStream(origemTemp).use { o -> i.copyTo(o) }
            } ?: continue

            val pfd = android.os.ParcelFileDescriptor.open(origemTemp, android.os.ParcelFileDescriptor.MODE_READ_ONLY)
            val renderer = android.graphics.pdf.PdfRenderer(pfd)
            try {
                for (i in 0 until renderer.pageCount) {
                    renderer.openPage(i).use { pagina ->
                        val escala = 2f
                        val bmp = Bitmap.createBitmap(
                            (pagina.width * escala).toInt().coerceAtLeast(1),
                            (pagina.height * escala).toInt().coerceAtLeast(1),
                            Bitmap.Config.ARGB_8888
                        )
                        pagina.render(bmp, null, null, android.graphics.pdf.PdfRenderer.Page.RENDER_MODE_FOR_PRINT)

                        val pageInfo = PdfDocument.PageInfo.Builder(pagina.width, pagina.height, paginaSaida).create()
                        val page = saida.startPage(pageInfo)
                        page.canvas.drawBitmap(
                            bmp,
                            Rect(0, 0, bmp.width, bmp.height),
                            RectF(0f, 0f, pagina.width.toFloat(), pagina.height.toFloat()),
                            Paint(Paint.FILTER_BITMAP_FLAG or Paint.ANTI_ALIAS_FLAG)
                        )
                        saida.finishPage(page)
                        bmp.recycle()
                        paginaSaida++
                    }
                }
            } finally {
                renderer.close()
                pfd.close()
                origemTemp.delete()
            }
        }

        if (paginaSaida == 1) {
            saida.close()
            destino.delete()
            return null
        }

        FileOutputStream(destino).use { saida.writeTo(it) }
        saida.close()
        destino
    } catch (e: Exception) {
        e.printStackTrace()
        null
    }
}

private const val PREF_RECIBOS_EMITENTE = "recibos_emitente_v1"
private const val PREF_RECIBOS_CLIENTES = "recibos_clientes_v1"
private const val PREF_RECIBOS_HISTORICO = "recibos_historico_v1"
private const val PREF_RECIBOS_CONTADOR = "recibos_contador_v1"
private const val PASTA_RECIBOS = "recibos"

private data class ReciboEmitente(
    val nome: String = "",
    val documento: String = "",
    val endereco: String = "",
    val cidade: String = "",
    val telefone: String = "",
    val email: String = "",
    val pix: String = "",
    val logoPath: String = ""
)

private data class ReciboCliente(
    val id: String = UUID.randomUUID().toString(),
    val nome: String = "",
    val documento: String = "",
    val endereco: String = "",
    val telefone: String = "",
    val email: String = ""
)

private data class ReciboRegistro(
    val id: String = UUID.randomUUID().toString(),
    val numero: Int = 0,
    val clienteNome: String = "",
    val servico: String = "",
    val valor: Double = 0.0,
    val data: String = "",
    val pdfPath: String = "",
    val criadoEm: String = ""
)

private fun emitenteParaJson(e: ReciboEmitente): JSONObject = JSONObject().apply {
    put("nome", e.nome); put("documento", e.documento); put("endereco", e.endereco)
    put("cidade", e.cidade); put("telefone", e.telefone); put("email", e.email)
    put("pix", e.pix); put("logoPath", e.logoPath)
}

private fun jsonParaEmitente(o: JSONObject?): ReciboEmitente = if (o == null) ReciboEmitente() else ReciboEmitente(
    o.optString("nome"), o.optString("documento"), o.optString("endereco"),
    o.optString("cidade"), o.optString("telefone"), o.optString("email"),
    o.optString("pix"), o.optString("logoPath")
)

private fun carregarEmitenteRecibos(context: Context): ReciboEmitente = try {
    val raw = context.getSharedPreferences(PREFS_NAME, Context.MODE_PRIVATE).getString(PREF_RECIBOS_EMITENTE, null)
    jsonParaEmitente(raw?.let { JSONObject(it) })
} catch (_: Exception) { ReciboEmitente() }

private fun salvarEmitenteRecibos(context: Context, e: ReciboEmitente) {
    context.getSharedPreferences(PREFS_NAME, Context.MODE_PRIVATE).edit()
        .putString(PREF_RECIBOS_EMITENTE, emitenteParaJson(e).toString()).apply()
}

private fun clienteParaJson(c: ReciboCliente): JSONObject = JSONObject().apply {
    put("id", c.id); put("nome", c.nome); put("documento", c.documento)
    put("endereco", c.endereco); put("telefone", c.telefone); put("email", c.email)
}

private fun jsonParaCliente(o: JSONObject): ReciboCliente = ReciboCliente(
    o.optString("id", UUID.randomUUID().toString()), o.optString("nome"),
    o.optString("documento"), o.optString("endereco"), o.optString("telefone"), o.optString("email")
)

private fun carregarClientesRecibos(context: Context): List<ReciboCliente> = try {
    val raw = context.getSharedPreferences(PREFS_NAME, Context.MODE_PRIVATE).getString(PREF_RECIBOS_CLIENTES, "[]")
    val arr = JSONArray(raw ?: "[]")
    (0 until arr.length()).map { jsonParaCliente(arr.getJSONObject(it)) }
} catch (_: Exception) { emptyList() }

private fun salvarClientesRecibos(context: Context, lista: List<ReciboCliente>) {
    val arr = JSONArray(); lista.forEach { arr.put(clienteParaJson(it)) }
    context.getSharedPreferences(PREFS_NAME, Context.MODE_PRIVATE).edit()
        .putString(PREF_RECIBOS_CLIENTES, arr.toString()).apply()
}

private fun carregarHistoricoRecibos(context: Context): List<ReciboRegistro> = try {
    val raw = context.getSharedPreferences(PREFS_NAME, Context.MODE_PRIVATE).getString(PREF_RECIBOS_HISTORICO, "[]")
    val arr = JSONArray(raw ?: "[]")
    (0 until arr.length()).map { i ->
        val o = arr.getJSONObject(i)
        ReciboRegistro(o.optString("id", UUID.randomUUID().toString()), o.optInt("numero"),
            o.optString("clienteNome"), o.optString("servico"), o.optDouble("valor", 0.0),
            o.optString("data"), o.optString("pdfPath"), o.optString("criadoEm"))
    }
} catch (_: Exception) { emptyList() }

private fun salvarHistoricoRecibos(context: Context, lista: List<ReciboRegistro>) {
    val arr = JSONArray()
    lista.forEach { r -> arr.put(JSONObject().apply {
        put("id", r.id); put("numero", r.numero); put("clienteNome", r.clienteNome)
        put("servico", r.servico); put("valor", r.valor); put("data", r.data)
        put("pdfPath", r.pdfPath); put("criadoEm", r.criadoEm)
    }) }
    context.getSharedPreferences(PREFS_NAME, Context.MODE_PRIVATE).edit()
        .putString(PREF_RECIBOS_HISTORICO, arr.toString()).apply()
}

private fun salvarLogoRecibo(context: Context, uri: Uri): String? {
    return try {
        val pasta = File(context.filesDir, PASTA_RECIBOS).apply { mkdirs() }
        val destino = File(pasta, "logo_emitente.png")
        val entrada = context.contentResolver.openInputStream(uri) ?: return null
        entrada.use { origem ->
            FileOutputStream(destino).use { saida -> origem.copyTo(saida) }
        }
        destino.absolutePath
    } catch (_: Exception) { null }
}

private fun formatarMoedaRecibo(valor: Double): String =
    java.text.NumberFormat.getCurrencyInstance(Locale("pt", "BR")).format(valor)

private fun desenharTextoMultilinhaRecibo(
    canvas: Canvas, texto: String, x: Float, yInicial: Float,
    paint: Paint, larguraMax: Float, alturaLinha: Float
): Float {
    var y = yInicial
    texto.split("\n").forEach { paragrafo ->
        var restante = paragrafo.trim()
        if (restante.isEmpty()) { y += alturaLinha; return@forEach }
        while (restante.isNotEmpty()) {
            val quantidade = paint.breakText(restante, true, larguraMax, null).coerceAtLeast(1)
            canvas.drawText(restante.substring(0, quantidade), x, y, paint)
            restante = restante.substring(quantidade).trimStart()
            y += alturaLinha
        }
    }
    return y
}

private fun gerarReciboPdf(
    context: Context, emitente: ReciboEmitente, cliente: ReciboCliente,
    numero: Int, servico: String, valor: Double, data: String,
    observacoes: String, imagens: List<Uri>
): File? {
    return try {
        val pasta = File(context.filesDir, PASTA_RECIBOS).apply { mkdirs() }
        val arquivo = File(pasta, "recibo_${numero}_${System.currentTimeMillis()}.pdf")
        val documento = PdfDocument()
        val info = PdfDocument.PageInfo.Builder(595, 842, 1).create()
        val pagina = documento.startPage(info)
        val canvas = pagina.canvas
        canvas.drawColor(Color.WHITE)
        var y = 45f

        if (emitente.logoPath.isNotBlank()) {
            val logo = BitmapFactory.decodeFile(emitente.logoPath)
            if (logo != null) {
                val largura = 110f
                val altura = (logo.height * (largura / logo.width)).coerceAtMost(70f)
                canvas.drawBitmap(logo, null, RectF(40f, y, 40f + largura, y + altura), null)
                y += altura + 18f
            }
        }

        val paintTitulo = Paint().apply { isAntiAlias = true; textSize = 22f; typeface = android.graphics.Typeface.DEFAULT_BOLD; color = Color.BLACK }
        val paintNegrito = Paint().apply { isAntiAlias = true; textSize = 12f; typeface = android.graphics.Typeface.DEFAULT_BOLD; color = Color.BLACK }
        val paintTexto = Paint().apply { isAntiAlias = true; textSize = 12f; color = Color.BLACK }
        val paintPequeno = Paint().apply { isAntiAlias = true; textSize = 10f; color = Color.DKGRAY }

        canvas.drawText("RECIBO", 40f, y, paintTitulo)
        canvas.drawText("Nº ${numero.toString().padStart(4, '0')}", 455f, y, paintNegrito)
        y += 18f
        canvas.drawText("Data: $data", 455f, y, paintPequeno)
        y += 28f

        val linhasEmitente = mutableListOf<String>()
        if (emitente.nome.isNotBlank()) linhasEmitente.add(emitente.nome)
        if (emitente.documento.isNotBlank()) linhasEmitente.add("Documento: ${emitente.documento}")
        if (emitente.endereco.isNotBlank()) linhasEmitente.add(emitente.endereco)
        val cidadeTel = listOf(emitente.cidade, emitente.telefone, emitente.email).filter { it.isNotBlank() }.joinToString(" • ")
        if (cidadeTel.isNotBlank()) linhasEmitente.add(cidadeTel)
        if (emitente.pix.isNotBlank()) linhasEmitente.add("Pix: ${emitente.pix}")
        if (linhasEmitente.isNotEmpty()) {
            y = desenharTextoMultilinhaRecibo(canvas, linhasEmitente.joinToString("\n"), 40f, y, paintTexto, 515f, 16f)
            y += 12f
        }

        canvas.drawLine(40f, y, 555f, y, Paint().apply { color = Color.LTGRAY; strokeWidth = 1f })
        y += 28f

        val clientePartes = mutableListOf<String>()
        clientePartes.add(cliente.nome.ifBlank { "cliente não identificado" })
        if (cliente.documento.isNotBlank()) clientePartes.add("portador do documento ${cliente.documento}")
        if (cliente.endereco.isNotBlank()) clientePartes.add("residente em ${cliente.endereco}")
        val servicoTexto = servico.ifBlank { "serviços prestados" }
        val corpo = "Recebi de ${clientePartes.joinToString(", ")} a importância de ${formatarMoedaRecibo(valor)} referente a $servicoTexto, realizado em $data."
        y = desenharTextoMultilinhaRecibo(canvas, corpo, 40f, y, paintTexto, 515f, 18f)
        y += 10f

        val valorPaint = Paint().apply { isAntiAlias = true; textSize = 18f; typeface = android.graphics.Typeface.DEFAULT_BOLD; color = Color.BLACK }
        canvas.drawText("Valor: ${formatarMoedaRecibo(valor)}", 40f, y, valorPaint)
        y += 32f

        if (observacoes.isNotBlank()) {
            canvas.drawText("Observações:", 40f, y, paintNegrito); y += 16f
            y = desenharTextoMultilinhaRecibo(canvas, observacoes, 40f, y, paintTexto, 515f, 16f)
            y += 12f
        }

        if (emitente.cidade.isNotBlank()) {
            canvas.drawText("${emitente.cidade}, $data", 40f, y, paintTexto)
            y += 45f
        } else {
            y += 30f
        }

        canvas.drawLine(40f, y, 260f, y, Paint().apply { color = Color.GRAY; strokeWidth = 1f })
        y += 14f
        canvas.drawText(emitente.nome.ifBlank { "Emitente" }, 40f, y, paintPequeno)
        documento.finishPage(pagina)

        imagens.forEachIndexed { indice, uri ->
            val bitmap = try {
                context.contentResolver.openInputStream(uri)?.use { BitmapFactory.decodeStream(it) }
            } catch (_: Exception) { null }
            if (bitmap != null) {
                val pageInfo = PdfDocument.PageInfo.Builder(595, 842, indice + 2).create()
                val pageImg = documento.startPage(pageInfo)
                pageImg.canvas.drawColor(Color.WHITE)
                val margem = 30f
                val escala = minOf((595f - margem * 2) / bitmap.width, (842f - margem * 2) / bitmap.height)
                val largura = bitmap.width * escala
                val altura = bitmap.height * escala
                val left = (595f - largura) / 2f
                val top = (842f - altura) / 2f
                pageImg.canvas.drawBitmap(bitmap, null, RectF(left, top, left + largura, top + altura), null)
                documento.finishPage(pageImg)
                bitmap.recycle()
            }
        }

        FileOutputStream(arquivo).use { documento.writeTo(it) }
        documento.close()
        arquivo
    } catch (e: Exception) { e.printStackTrace(); null }
}

@Composable
fun DialogGeradorRecibos(onDismiss: () -> Unit) {
    val context = LocalContext.current
    val scope = rememberCoroutineScope()
    var tela by remember { mutableStateOf("menu") }
    var emitente by remember { mutableStateOf(carregarEmitenteRecibos(context)) }
    var clientes by remember { mutableStateOf(carregarClientesRecibos(context)) }
    var historico by remember { mutableStateOf(carregarHistoricoRecibos(context)) }

    val titulo = when (tela) {
        "emitente" -> "Dados Fixos do Emitente"
        "clientes" -> "Clientes"
        "gerar" -> "Gerar Recibo"
        "historico" -> "Histórico de Recibos"
        else -> "Gerador de Recibos"
    }

    AlertDialog(
        onDismissRequest = onDismiss,
        title = { Text("🧾 $titulo", fontWeight = FontWeight.Bold) },
        text = {
            Column(Modifier.fillMaxWidth().verticalScroll(rememberScrollState()), verticalArrangement = Arrangement.spacedBy(10.dp)) {
                when (tela) {
                    "menu" -> {
                        Button(onClick = { tela = "gerar" }, modifier = Modifier.fillMaxWidth()) { Text("Gerar Recibo") }
                        OutlinedButton(onClick = { tela = "emitente" }, modifier = Modifier.fillMaxWidth()) { Text("Dados Fixos do Emitente") }
                        OutlinedButton(onClick = { tela = "historico" }, modifier = Modifier.fillMaxWidth()) { Text("Histórico de Recibos") }
                        OutlinedButton(onClick = { tela = "clientes" }, modifier = Modifier.fillMaxWidth()) { Text("Clientes") }
                    }
                    "emitente" -> TelaEmitenteRecibo(context, emitente) { novo -> emitente = novo; salvarEmitenteRecibos(context, novo) }
                    "clientes" -> TelaClientesRecibo(context, clientes) { novo -> clientes = novo; salvarClientesRecibos(context, novo) }
                    "gerar" -> TelaGerarRecibo(
                        context, emitente, clientes,
                        onSalvarCliente = { c -> clientes = clientes + c; salvarClientesRecibos(context, clientes) },
                        onGerado = { registro -> historico = listOf(registro) + historico; salvarHistoricoRecibos(context, historico); tela = "historico" },
                        onIrEmitente = { tela = "emitente" }
                    )
                    "historico" -> TelaHistoricoRecibos(historico)
                }
            }
        },
        confirmButton = {
            if (tela == "menu") Button(onClick = onDismiss) { Text("Fechar") }
            else TextButton(onClick = { tela = "menu" }) { Text("Voltar") }
        }
    )
}

@Composable
private fun TelaEmitenteRecibo(context: Context, inicial: ReciboEmitente, onSalvar: (ReciboEmitente) -> Unit) {
    var nome by remember { mutableStateOf(inicial.nome) }
    var documento by remember { mutableStateOf(inicial.documento) }
    var endereco by remember { mutableStateOf(inicial.endereco) }
    var cidade by remember { mutableStateOf(inicial.cidade) }
    var telefone by remember { mutableStateOf(inicial.telefone) }
    var email by remember { mutableStateOf(inicial.email) }
    var pix by remember { mutableStateOf(inicial.pix) }
    var logoPath by remember { mutableStateOf(inicial.logoPath) }
    val launcherLogo = rememberLauncherForActivityResult(ActivityResultContracts.GetContent()) { uri ->
        if (uri != null) salvarLogoRecibo(context, uri)?.let { logoPath = it }
    }
    OutlinedTextField(nome, { nome = it }, label = { Text("Nome ou razão social") }, modifier = Modifier.fillMaxWidth())
    OutlinedTextField(documento, { documento = it }, label = { Text("CPF ou CNPJ") }, modifier = Modifier.fillMaxWidth())
    OutlinedTextField(endereco, { endereco = it }, label = { Text("Endereço") }, modifier = Modifier.fillMaxWidth())
    OutlinedTextField(cidade, { cidade = it }, label = { Text("Cidade") }, modifier = Modifier.fillMaxWidth())
    OutlinedTextField(telefone, { telefone = it }, label = { Text("Telefone") }, modifier = Modifier.fillMaxWidth())
    OutlinedTextField(email, { email = it }, label = { Text("E-mail") }, modifier = Modifier.fillMaxWidth())
    OutlinedTextField(pix, { pix = it }, label = { Text("Chave Pix (opcional)") }, modifier = Modifier.fillMaxWidth())
    OutlinedButton(onClick = { launcherLogo.launch("image/*") }, modifier = Modifier.fillMaxWidth()) {
        Text(if (logoPath.isBlank()) "Adicionar logo do emitente" else "Trocar logo do emitente")
    }
    if (logoPath.isNotBlank()) Text("Logo salva.", style = MaterialTheme.typography.bodySmall)
    Button(onClick = {
        onSalvar(ReciboEmitente(nome, documento, endereco, cidade, telefone, email, pix, logoPath))
        Toast.makeText(context, "Dados do emitente salvos.", Toast.LENGTH_SHORT).show()
    }, modifier = Modifier.fillMaxWidth()) { Text("Salvar dados do emitente") }
}

@Composable
private fun TelaClientesRecibo(context: Context, clientes: List<ReciboCliente>, onSalvar: (List<ReciboCliente>) -> Unit) {
    var nome by remember { mutableStateOf("") }
    var documento by remember { mutableStateOf("") }
    var endereco by remember { mutableStateOf("") }
    var telefone by remember { mutableStateOf("") }
    var email by remember { mutableStateOf("") }
    if (clientes.isEmpty()) Text("Nenhum cliente cadastrado.")
    clientes.forEach { c ->
        OutlinedCard(Modifier.fillMaxWidth()) {
            Row(Modifier.fillMaxWidth().padding(10.dp), horizontalArrangement = Arrangement.SpaceBetween, verticalAlignment = Alignment.CenterVertically) {
                Column(Modifier.weight(1f)) {
                    Text(c.nome, fontWeight = FontWeight.Bold)
                    if (c.documento.isNotBlank()) Text(c.documento, style = MaterialTheme.typography.bodySmall)
                }
                TextButton(onClick = { onSalvar(clientes.filter { it.id != c.id }) }) { Text("Excluir") }
            }
        }
    }
    HorizontalDivider()
    Text("Novo cliente", fontWeight = FontWeight.Bold)
    OutlinedTextField(nome, { nome = it }, label = { Text("Nome") }, modifier = Modifier.fillMaxWidth())
    OutlinedTextField(documento, { documento = it }, label = { Text("CPF ou CNPJ") }, modifier = Modifier.fillMaxWidth())
    OutlinedTextField(endereco, { endereco = it }, label = { Text("Endereço") }, modifier = Modifier.fillMaxWidth())
    OutlinedTextField(telefone, { telefone = it }, label = { Text("Telefone") }, modifier = Modifier.fillMaxWidth())
    OutlinedTextField(email, { email = it }, label = { Text("E-mail") }, modifier = Modifier.fillMaxWidth())
    Button(onClick = {
        if (nome.isNotBlank()) {
            onSalvar(clientes + ReciboCliente(nome = nome, documento = documento, endereco = endereco, telefone = telefone, email = email))
            nome = ""; documento = ""; endereco = ""; telefone = ""; email = ""
            Toast.makeText(context, "Cliente salvo.", Toast.LENGTH_SHORT).show()
        }
    }, modifier = Modifier.fillMaxWidth()) { Text("Salvar cliente") }
}

@Composable
private fun TelaGerarRecibo(
    context: Context, emitente: ReciboEmitente, clientes: List<ReciboCliente>,
    onSalvarCliente: (ReciboCliente) -> Unit, onGerado: (ReciboRegistro) -> Unit,
    onIrEmitente: () -> Unit
) {
    val scope = rememberCoroutineScope()
    var clienteSelecionado by remember { mutableStateOf(if (clientes.isEmpty()) "novo" else clientes.first().id) }
    var expandir by remember { mutableStateOf(false) }
    var nomeNovo by remember { mutableStateOf("") }
    var docNovo by remember { mutableStateOf("") }
    var endNovo by remember { mutableStateOf("") }
    var telNovo by remember { mutableStateOf("") }
    var emailNovo by remember { mutableStateOf("") }
    var servico by remember { mutableStateOf("") }
    var valor by remember { mutableStateOf("") }
    var data by remember { mutableStateOf(SimpleDateFormat("dd/MM/yyyy", Locale("pt", "BR")).format(Date())) }
    var observacoes by remember { mutableStateOf("") }
    var imagens by remember { mutableStateOf<List<Uri>>(emptyList()) }
    var processando by remember { mutableStateOf(false) }
    val launcherImagens = rememberLauncherForActivityResult(ActivityResultContracts.GetMultipleContents()) { uris -> if (uris.isNotEmpty()) imagens = uris }

    if (emitente.nome.isBlank()) {
        Text("Cadastre os dados do emitente antes de gerar o recibo.", color = MaterialTheme.colorScheme.error)
        OutlinedButton(onClick = onIrEmitente, modifier = Modifier.fillMaxWidth()) { Text("Ir para Dados do Emitente") }
    }
    Text("Cliente", fontWeight = FontWeight.Bold)
    Box {
        OutlinedButton(onClick = { expandir = true }, modifier = Modifier.fillMaxWidth()) {
            Text(clientes.firstOrNull { it.id == clienteSelecionado }?.nome ?: "Novo cliente")
        }
        DropdownMenu(expanded = expandir, onDismissRequest = { expandir = false }) {
            DropdownMenuItem(text = { Text("Novo cliente") }, onClick = { clienteSelecionado = "novo"; expandir = false })
            clientes.forEach { c ->
                DropdownMenuItem(text = { Text(c.nome) }, onClick = { clienteSelecionado = c.id; expandir = false })
            }
        }
    }
    if (clienteSelecionado == "novo") {
        OutlinedTextField(nomeNovo, { nomeNovo = it }, label = { Text("Nome do cliente") }, modifier = Modifier.fillMaxWidth())
        OutlinedTextField(docNovo, { docNovo = it }, label = { Text("CPF ou CNPJ (opcional)") }, modifier = Modifier.fillMaxWidth())
        OutlinedTextField(endNovo, { endNovo = it }, label = { Text("Endereço (opcional)") }, modifier = Modifier.fillMaxWidth())
        OutlinedTextField(telNovo, { telNovo = it }, label = { Text("Telefone (opcional)") }, modifier = Modifier.fillMaxWidth())
        OutlinedTextField(emailNovo, { emailNovo = it }, label = { Text("E-mail (opcional)") }, modifier = Modifier.fillMaxWidth())
    }
    OutlinedTextField(servico, { servico = it }, label = { Text("Serviço prestado") }, modifier = Modifier.fillMaxWidth())
    OutlinedTextField(valor, { valor = it }, label = { Text("Valor (ex.: 500,00)") }, keyboardOptions = KeyboardOptions(keyboardType = KeyboardType.Decimal), modifier = Modifier.fillMaxWidth())
    OutlinedTextField(data, { data = it }, label = { Text("Data") }, modifier = Modifier.fillMaxWidth())
    OutlinedTextField(observacoes, { observacoes = it }, label = { Text("Observações (opcional)") }, modifier = Modifier.fillMaxWidth())
    OutlinedButton(onClick = { launcherImagens.launch("image/*") }, modifier = Modifier.fillMaxWidth()) {
        Text(if (imagens.isEmpty()) "Adicionar imagens do serviço" else "${imagens.size} imagem(ns) do serviço")
    }
    if (imagens.isNotEmpty()) TextButton(onClick = { imagens = emptyList() }) { Text("Remover imagens") }
    Button(onClick = {
        val cliente = if (clienteSelecionado == "novo") ReciboCliente(nome = nomeNovo, documento = docNovo, endereco = endNovo, telefone = telNovo, email = emailNovo) else clientes.firstOrNull { it.id == clienteSelecionado }
        val valorNum = valor.replace(".", "").replace(",", ".").toDoubleOrNull() ?: 0.0
        if (cliente == null || cliente.nome.isBlank() || servico.isBlank() || valorNum <= 0.0) {
            Toast.makeText(context, "Informe cliente, serviço e valor.", Toast.LENGTH_SHORT).show()
            return@Button
        }
        processando = true
        scope.launch(Dispatchers.IO) {
            val prefs = context.getSharedPreferences(PREFS_NAME, Context.MODE_PRIVATE)
            val numero = prefs.getInt(PREF_RECIBOS_CONTADOR, 0) + 1
            val pdf = gerarReciboPdf(context, emitente, cliente, numero, servico, valorNum, data, observacoes, imagens)
            withContext(Dispatchers.Main) {
                processando = false
                if (pdf != null) {
                    prefs.edit().putInt(PREF_RECIBOS_CONTADOR, numero).apply()
                    if (clienteSelecionado == "novo") onSalvarCliente(cliente)
                    onGerado(ReciboRegistro(numero = numero, clienteNome = cliente.nome, servico = servico, valor = valorNum, data = data, pdfPath = pdf.absolutePath, criadoEm = dataHojeFormatada()))
                    Toast.makeText(context, "Recibo gerado.", Toast.LENGTH_SHORT).show()
                } else Toast.makeText(context, "Falha ao gerar o recibo.", Toast.LENGTH_SHORT).show()
            }
        }
    }, enabled = !processando && emitente.nome.isNotBlank(), modifier = Modifier.fillMaxWidth()) {
        Text(if (processando) "Gerando..." else "Gerar recibo em PDF")
    }
}

@Composable
private fun TelaHistoricoRecibos(historico: List<ReciboRegistro>) {
    val context = LocalContext.current
    if (historico.isEmpty()) Text("Nenhum recibo gerado ainda.")
    historico.forEach { r ->
        OutlinedCard(Modifier.fillMaxWidth()) {
            Column(Modifier.padding(10.dp), verticalArrangement = Arrangement.spacedBy(4.dp)) {
                Text("Recibo nº ${r.numero.toString().padStart(4, '0')}", fontWeight = FontWeight.Bold)
                Text("${r.clienteNome} • ${formatarMoedaRecibo(r.valor)}")
                Text("${r.servico} • ${r.data}", style = MaterialTheme.typography.bodySmall)
                Row(horizontalArrangement = Arrangement.spacedBy(8.dp)) {
                    TextButton(onClick = { if (File(r.pdfPath).exists()) abrirPdfComFileProvider(context, r.pdfPath, "Abrir recibo") }) { Text("Abrir") }
                    TextButton(onClick = { if (File(r.pdfPath).exists()) compartilharPdfComFileProvider(context, File(r.pdfPath)) }) { Text("Compartilhar") }
                }
            }
        }
    }
}

@Composable
fun DialogExtrasPdf(onDismiss: () -> Unit) {
    val context = LocalContext.current
    val coroutineScope = rememberCoroutineScope()

    var imagensSelecionadas by remember { mutableStateOf<List<Uri>>(emptyList()) }
    var pdfsSelecionados by remember { mutableStateOf<List<Uri>>(emptyList()) }
    var processando by remember { mutableStateOf(false) }
    var arquivoGerado by remember { mutableStateOf<File?>(null) }
    var tituloResultado by remember { mutableStateOf("") }
    var mostrarGeradorRecibos by remember { mutableStateOf(false) }
    var mostrarGerarPdf by remember { mutableStateOf(false) }
    var ferramentaPdf by remember { mutableStateOf("") }

    val launcherImagens = rememberLauncherForActivityResult(ActivityResultContracts.GetMultipleContents()) { uris ->
        if (uris.isNotEmpty()) {
            imagensSelecionadas = uris
        }
    }

    val launcherPdfs = rememberLauncherForActivityResult(ActivityResultContracts.OpenMultipleDocuments()) { uris ->
        if (uris.isNotEmpty()) {
            pdfsSelecionados = uris
        }
    }

    fun fecharTudo() {
        limparExtrasPdfTemporarios(context)
        arquivoGerado = null
        onDismiss()
    }

    DisposableEffect(Unit) {
        onDispose { limparExtrasPdfTemporarios(context) }
    }

    if (mostrarGeradorRecibos) {
        DialogGeradorRecibos { mostrarGeradorRecibos = false }
        return
    }

    if (mostrarGerarPdf) {
        AlertDialog(
            onDismissRequest = { mostrarGerarPdf = false },
            title = { Text("Gerar PDF", fontWeight = FontWeight.Bold) },
            text = {
                Column(verticalArrangement = Arrangement.spacedBy(10.dp)) {
                    Button(onClick = { ferramentaPdf = "imagem"; mostrarGerarPdf = false; launcherImagens.launch("image/*") }, modifier = Modifier.fillMaxWidth()) {
                        Text("Imagem para PDF")
                    }
                    OutlinedButton(onClick = { ferramentaPdf = "juntar"; mostrarGerarPdf = false; launcherPdfs.launch(arrayOf("application/pdf")) }, modifier = Modifier.fillMaxWidth()) {
                        Text("Juntar PDFs")
                    }
                }
            },
            confirmButton = { TextButton(onClick = { mostrarGerarPdf = false }) { Text("Fechar") } }
        )
        return
    }

    if (arquivoGerado != null) {
        val pdf = arquivoGerado!!
        AlertDialog(
            onDismissRequest = { arquivoGerado = null },
            title = { Text(tituloResultado.ifBlank { "PDF pronto" }, fontWeight = FontWeight.Bold) },
            text = {
                Text(
                    "Arquivo temporário gerado:\n${pdf.name}\n\nSerá removido automaticamente ao fechar.",
                    style = MaterialTheme.typography.bodyMedium
                )
            },
            confirmButton = {
                Button(onClick = { abrirPdfComFileProvider(context, pdf.absolutePath, "Abrir PDF") }) {
                    Text("Abrir")
                }
            },
            dismissButton = {
                Row(horizontalArrangement = Arrangement.spacedBy(8.dp)) {
                    OutlinedButton(onClick = { compartilharPdfComFileProvider(context, pdf) }) {
                        Text("Compartilhar")
                    }
                    TextButton(onClick = { arquivoGerado = null }) {
                        Text("Fechar")
                    }
                }
            }
        )
        return
    }

    AlertDialog(
        onDismissRequest = { fecharTudo() },
        title = { Text("🧰 Extras • PDF", fontWeight = FontWeight.Bold) },
        text = {
            Column(
                modifier = Modifier.fillMaxWidth().verticalScroll(rememberScrollState()),
                verticalArrangement = Arrangement.spacedBy(12.dp)
            ) {
                Button(onClick = { mostrarGeradorRecibos = true }, modifier = Modifier.fillMaxWidth()) {
                    Text("🧾 Gerador de Recibos")
                }
                OutlinedButton(onClick = { mostrarGerarPdf = true }, modifier = Modifier.fillMaxWidth()) {
                    Text("📄 Gerar PDF")
                }
                if (ferramentaPdf == "imagem") {
                OutlinedCard(modifier = Modifier.fillMaxWidth()) {
                    Column(Modifier.padding(12.dp), verticalArrangement = Arrangement.spacedBy(8.dp)) {
                        Text("Imagem para PDF (A4)", fontWeight = FontWeight.Bold)
                        Text(
                            if (imagensSelecionadas.isEmpty()) "Nenhuma imagem selecionada"
                            else "${imagensSelecionadas.size} imagem(ns) selecionada(s)",
                            style = MaterialTheme.typography.bodySmall,
                            color = MaterialTheme.colorScheme.onSurfaceVariant
                        )
                        OutlinedButton(
                            onClick = { launcherImagens.launch("image/*") },
                            enabled = !processando,
                            modifier = Modifier.fillMaxWidth()
                        ) {
                            Text("Selecionar imagens")
                        }
                        Button(
                            onClick = {
                                processando = true
                                coroutineScope.launch(Dispatchers.IO) {
                                    val gerado = gerarPdfDeImagensTemp(context, imagensSelecionadas)
                                    withContext(Dispatchers.Main) {
                                        processando = false
                                        if (gerado != null) {
                                            tituloResultado = "Imagem para PDF"
                                            arquivoGerado = gerado
                                        } else {
                                            Toast.makeText(context, "Falha ao gerar PDF das imagens.", Toast.LENGTH_SHORT).show()
                                        }
                                    }
                                }
                            },
                            enabled = imagensSelecionadas.isNotEmpty() && !processando,
                            modifier = Modifier.fillMaxWidth()
                        ) {
                            Text(if (processando) "Gerando..." else "Gerar PDF")
                        }
                    }
                }

                }
                if (ferramentaPdf == "juntar") {
                OutlinedCard(modifier = Modifier.fillMaxWidth()) {
                    Column(Modifier.padding(12.dp), verticalArrangement = Arrangement.spacedBy(8.dp)) {
                        Text("Juntar PDFs", fontWeight = FontWeight.Bold)
                        Text(
                            if (pdfsSelecionados.isEmpty()) "Selecione 2 ou mais PDFs"
                            else "${pdfsSelecionados.size} PDF(s) selecionado(s)",
                            style = MaterialTheme.typography.bodySmall,
                            color = MaterialTheme.colorScheme.onSurfaceVariant
                        )
                        OutlinedButton(
                            onClick = { launcherPdfs.launch(arrayOf("application/pdf")) },
                            enabled = !processando,
                            modifier = Modifier.fillMaxWidth()
                        ) {
                            Text("Selecionar PDFs")
                        }
                        Button(
                            onClick = {
                                processando = true
                                coroutineScope.launch(Dispatchers.IO) {
                                    val gerado = juntarPdfsTemp(context, pdfsSelecionados)
                                    withContext(Dispatchers.Main) {
                                        processando = false
                                        if (gerado != null) {
                                            tituloResultado = "PDFs unidos"
                                            arquivoGerado = gerado
                                        } else {
                                            Toast.makeText(context, "Selecione ao menos 2 PDFs válidos.", Toast.LENGTH_SHORT).show()
                                        }
                                    }
                                }
                            },
                            enabled = pdfsSelecionados.size >= 2 && !processando,
                            modifier = Modifier.fillMaxWidth()
                        ) {
                            Text(if (processando) "Unindo..." else "Juntar PDFs")
                        }
                    }
                }
                }
            }
        },
        confirmButton = { TextButton(onClick = { fecharTudo() }) { Text("Fechar") } }
    )
}

private fun unidadeParaJson(u: UnidadeResidencial): JSONObject = JSONObject().apply {
    put("id", u.id); put("residencialId", u.residencialId); put("condominio", u.condominio); put("imovel", u.imovel); put("locatario", u.locatario); put("cpf", u.cpf)
    put("contato", u.contato); put("chavePix", u.chavePix); put("vencimentoTexto", u.vencimentoTexto); put("valorAluguel", u.valorAluguel); put("valorAgua", u.valorAgua)
    put("tarifaEnergia", u.tarifaEnergia); put("energiaFixa", u.energiaFixa); put("ultimaLeitura", u.ultimaLeitura); put("dataLeituraManual", u.dataLeituraManual)
    put("inicioContrato", u.inicioContrato); put("vencimentoContrato", u.vencimentoContrato); put("dataLimiteMoradia", u.dataLimiteMoradia)
    put("valorCaucao", u.valorCaucao); put("dataPagamentoCaucao", u.dataPagamentoCaucao); put("nomeArquivoContrato", u.nomeArquivoContrato); put("caminhoContratoPdf", u.caminhoContratoPdf)
}
private fun jsonParaUnidade(o: JSONObject): UnidadeResidencial {
    val cond = o.optString("condominio", "RESIDENCIAL LARA ALVES")
    val resId = o.optString("residencialId", if (cond.contains("LIMA", ignoreCase = true)) RESIDENCIAL_LIMA else RESIDENCIAL_LARA)
    return UnidadeResidencial(o.optString("id", UUID.randomUUID().toString()), resId, cond, o.optString("imovel", ""), o.optString("locatario", ""), o.optString("cpf", "Não informado"), o.optString("contato", ""), o.optString("chavePix", ""), o.optString("vencimentoTexto", "Dia 02"), o.optDouble("valorAluguel", 0.0), o.optDouble("valorAgua", 0.0), o.optDouble("tarifaEnergia", 1.21), o.optBoolean("energiaFixa", false), o.optDouble("ultimaLeitura", 0.0), o.optString("dataLeituraManual", ""), o.optString("inicioContrato", "Não informado"), o.optString("vencimentoContrato", "Não informado"), o.optString("dataLimiteMoradia", ""), o.optDouble("valorCaucao", 0.0), o.optString("dataPagamentoCaucao", ""), o.optString("nomeArquivoContrato", ""), o.optString("caminhoContratoPdf", ""))
}
fun salvarUnidades(context: Context, unidades: List<UnidadeResidencial>) { val arr = JSONArray(); unidades.forEach { arr.put(unidadeParaJson(it)) }; context.getSharedPreferences(PREFS_NAME, Context.MODE_PRIVATE).edit().putString("unidades_v5", arr.toString()).apply() }
fun carregarUnidades(context: Context): List<UnidadeResidencial> { val raw = context.getSharedPreferences(PREFS_NAME, Context.MODE_PRIVATE).getString("unidades_v5", null) ?: return emptyList(); return try { val arr = JSONArray(raw); (0 until arr.length()).map { jsonParaUnidade(arr.getJSONObject(it)) } } catch (_: Exception) { emptyList() } }

fun salvarFaturasFechadas(context: Context, mapa: Map<String, FaturaFechada>) {
    val arr = JSONArray()
    mapa.values.forEach { f -> arr.put(JSONObject().apply { put("unidadeId", f.unidadeId); put("referencia", f.referencia); put("dataFechamento", f.dataFechamento); put("leituraAnterior", f.leituraAnterior); put("leituraAtual", f.leituraAtual); put("consumoEnergia", f.consumoEnergia); put("valorAluguelUnitario", f.valorAluguelUnitario); put("valorAguaUnitario", f.valorAguaUnitario); put("tarifaEnergiaUnitaria", f.tarifaEnergiaUnitaria); put("energiaFixa", f.energiaFixa); put("totalAluguel", f.totalAluguel); put("totalAgua", f.totalAgua); put("totalEnergia", f.totalEnergia); put("valorTotal", f.valorTotal); put("pago", f.pago); put("dataPagamento", f.dataPagamento); put("caminhoFotoMedidor", f.caminhoFotoMedidor); put("mostrarQrCode", f.mostrarQrCode); put("chavePixFatura", f.chavePixFatura) }) }
    context.getSharedPreferences(PREFS_NAME, Context.MODE_PRIVATE).edit().putString("faturas_fechadas_v1", arr.toString()).apply()
}
fun carregarFaturasFechadas(context: Context): Map<String, FaturaFechada> {
    val raw = context.getSharedPreferences(PREFS_NAME, Context.MODE_PRIVATE).getString("faturas_fechadas_v1", null) ?: return emptyMap()
    return try {
        val arr = JSONArray(raw); val map = mutableMapOf<String, FaturaFechada>()
        for (i in 0 until arr.length()) { val o = arr.getJSONObject(i); val id = o.optString("unidadeId"); if (id.isNotBlank()) map[id] = FaturaFechada(id, o.optString("referencia"), o.optString("dataFechamento"), o.optDouble("leituraAnterior"), o.optDouble("leituraAtual"), o.optDouble("consumoEnergia"), o.optDouble("valorAluguelUnitario"), o.optDouble("valorAguaUnitario"), o.optDouble("tarifaEnergiaUnitaria"), o.optBoolean("energiaFixa", false), o.optDouble("totalAluguel"), o.optDouble("totalAgua"), o.optDouble("totalEnergia"), o.optDouble("valorTotal"), o.optBoolean("pago", false), o.optString("dataPagamento", ""), o.optString("caminhoFotoMedidor", ""), o.optBoolean("mostrarQrCode", true), o.optString("chavePixFatura", "")) }
        map
    } catch (_: Exception) { emptyMap() }
}

private fun docParaJson(d: DocumentoHistorico): JSONObject = JSONObject().apply { put("id", d.id); put("unidadeId", d.unidadeId); put("imovel", d.imovel); put("locatario", d.locatario); put("cpf", d.cpf); put("tipo", d.tipo); put("titulo", d.titulo); put("referencia", d.referencia); put("dataGeracao", d.dataGeracao); put("valorTotal", d.valorTotal); put("texto", d.texto); put("caminhoPdf", d.caminhoPdf); put("contratoEncerrado", d.contratoEncerrado); put("dataEncerramentoContrato", d.dataEncerramentoContrato); put("timestamp", d.timestamp) }
private fun jsonParaDoc(o: JSONObject): DocumentoHistorico = DocumentoHistorico(o.optString("id", UUID.randomUUID().toString()), o.optString("unidadeId", ""), o.optString("imovel", ""), o.optString("locatario", ""), o.optString("cpf", ""), o.optString("tipo", ""), o.optString("titulo", ""), o.optString("referencia", ""), o.optString("dataGeracao", ""), o.optDouble("valorTotal", 0.0), o.optString("texto", ""), o.optString("caminhoPdf", ""), o.optBoolean("contratoEncerrado", false), o.optString("dataEncerramentoContrato", ""), o.optLong("timestamp", 0L))
fun salvarHistoricoDocumentos(context: Context, lista: List<DocumentoHistorico>) { val arr = JSONArray(); lista.forEach { arr.put(docParaJson(it)) }; context.getSharedPreferences(PREFS_NAME, Context.MODE_PRIVATE).edit().putString("historico_documentos_v1", arr.toString()).apply() }
fun carregarHistoricoDocumentos(context: Context): List<DocumentoHistorico> { val raw = context.getSharedPreferences(PREFS_NAME, Context.MODE_PRIVATE).getString("historico_documentos_v1", null) ?: return emptyList(); return try { val arr = JSONArray(raw); (0 until arr.length()).map { jsonParaDoc(arr.getJSONObject(it)) } } catch (_: Exception) { emptyList() } }

fun salvarContratosEncerrados(context: Context, lista: List<ContratoEncerradoRegistro>) {
    val arr = JSONArray()
    lista.forEach { r -> val docsArr = JSONArray(); r.documentos.forEach { docsArr.put(docParaJson(it)) }; arr.put(JSONObject().apply { put("id", r.id); put("unidade", unidadeParaJson(r.unidade)); put("dataEncerramento", r.dataEncerramento); put("documentos", docsArr) }) }
    context.getSharedPreferences(PREFS_NAME, Context.MODE_PRIVATE).edit().putString("contratos_encerrados_v1", arr.toString()).apply()
}
fun carregarContratosEncerrados(context: Context): List<ContratoEncerradoRegistro> {
    val raw = context.getSharedPreferences(PREFS_NAME, Context.MODE_PRIVATE).getString("contratos_encerrados_v1", null) ?: return emptyList()
    return try {
        val arr = JSONArray(raw)
        (0 until arr.length()).map { i ->
            val o = arr.getJSONObject(i); val uObj = o.optJSONObject("unidade"); val u = if (uObj != null) jsonParaUnidade(uObj) else UnidadeResidencial(imovel = o.optString("imovel", "Unidade"), locatario = o.optString("locatario", ""), cpf = o.optString("cpf", ""), vencimentoTexto = "Dia 02", valorAluguel = 0.0, valorAgua = 0.0, tarifaEnergia = 1.21, ultimaLeitura = 0.0, inicioContrato = "", vencimentoContrato = "")
            val docsArr = o.optJSONArray("documentos") ?: JSONArray(); val docs = (0 until docsArr.length()).map { jsonParaDoc(docsArr.getJSONObject(it)) }
            ContratoEncerradoRegistro(o.optString("id", UUID.randomUUID().toString()), u, o.optString("dataEncerramento", ""), docs)
        }
    } catch (_: Exception) { emptyList() }
}

fun salvarDespesas(context: Context, lista: List<Despesa>) {
    val arr = JSONArray()
    lista.forEach { d -> arr.put(JSONObject().apply { put("id", d.id); put("residencialId", d.residencialId); put("data", d.data); put("descricao", d.descricao); put("valor", d.valor); put("mesReferencia", d.mesReferencia); put("destino", d.destino) }) }
    context.getSharedPreferences(PREFS_NAME, Context.MODE_PRIVATE).edit().putString("despesas_v1", arr.toString()).apply()
}
fun carregarDespesas(context: Context): List<Despesa> {
    val raw = context.getSharedPreferences(PREFS_NAME, Context.MODE_PRIVATE).getString("despesas_v1", null) ?: return emptyList()
    return try {
        val arr = JSONArray(raw); (0 until arr.length()).map { i -> val o = arr.getJSONObject(i); Despesa(o.optString("id", UUID.randomUUID().toString()), o.optString("residencialId", RESIDENCIAL_LARA), o.optString("data", ""), o.optString("descricao", ""), o.optDouble("valor", 0.0), o.optString("mesReferencia", ""), o.optString("destino", "Geral")) }
    } catch (_: Exception) { emptyList() }
}

fun salvarHistoricoPagamentos(context: Context, lista: List<RegistroPagamento>) {
    val arr = JSONArray()
    lista.forEach { r -> arr.put(JSONObject().apply { put("id", r.id); put("unidadeId", r.unidadeId); put("imovel", r.imovel); put("locatario", r.locatario); put("mesReferencia", r.mesReferencia); put("valor", r.valor); put("status", r.status); put("dataPagamento", r.dataPagamento); put("timestamp", r.timestamp) }) }
    context.getSharedPreferences(PREFS_NAME, Context.MODE_PRIVATE).edit().putString(CHAVE_HISTORICO_PAGAMENTOS, arr.toString()).apply()
}
fun carregarHistoricoPagamentos(context: Context): List<RegistroPagamento> {
    val raw = context.getSharedPreferences(PREFS_NAME, Context.MODE_PRIVATE).getString(CHAVE_HISTORICO_PAGAMENTOS, null) ?: return emptyList()
    return try {
        val arr = JSONArray(raw); (0 until arr.length()).map { i -> val o = arr.getJSONObject(i); RegistroPagamento(o.optString("id", UUID.randomUUID().toString()), o.optString("unidadeId", ""), o.optString("imovel", ""), o.optString("locatario", ""), o.optString("mesReferencia", ""), o.optDouble("valor", 0.0), o.optString("status", "PAGO"), o.optString("dataPagamento", ""), o.optLong("timestamp", 0L)) }
    } catch (_: Exception) { emptyList() }
}

private data class ContatoLocatarioItem(
    val id: String = UUID.randomUUID().toString(),
    val nome: String,
    val telefone: String
)

private const val CHAVE_CONTATOS_LOCATARIO = "contatos_locatario_v1"

private fun carregarContatosUnidade(context: Context, unidade: UnidadeResidencial): List<ContatoLocatarioItem> {
    val prefs = context.getSharedPreferences(PREFS_NAME, Context.MODE_PRIVATE)
    val raw = prefs.getString(CHAVE_CONTATOS_LOCATARIO, "{}") ?: "{}"
    return try {
        val obj = JSONObject(raw)
        val arr = obj.optJSONArray(unidade.id)
        if (arr != null && arr.length() > 0) {
            (0 until arr.length()).map { i ->
                val item = arr.getJSONObject(i)
                ContatoLocatarioItem(
                    id = item.optString("id", UUID.randomUUID().toString()),
                    nome = item.optString("nome", "Locatário"),
                    telefone = item.optString("telefone", "")
                )
            }
        } else if (unidade.contato.isNotBlank()) {
            listOf(ContatoLocatarioItem(nome = unidade.locatario, telefone = unidade.contato))
        } else {
            emptyList()
        }
    } catch (_: Exception) {
        if (unidade.contato.isNotBlank()) listOf(ContatoLocatarioItem(nome = unidade.locatario, telefone = unidade.contato))
        else emptyList()
    }
}

private fun salvarContatosUnidade(context: Context, unidadeId: String, lista: List<ContatoLocatarioItem>) {
    val prefs = context.getSharedPreferences(PREFS_NAME, Context.MODE_PRIVATE)
    val raiz = try { JSONObject(prefs.getString(CHAVE_CONTATOS_LOCATARIO, "{}") ?: "{}") } catch (_: Exception) { JSONObject() }
    val arr = JSONArray()
    lista.forEach { c ->
        arr.put(JSONObject().apply {
            put("id", c.id)
            put("nome", c.nome)
            put("telefone", c.telefone)
        })
    }
    raiz.put(unidadeId, arr)
    prefs.edit().putString(CHAVE_CONTATOS_LOCATARIO, raiz.toString()).apply()
}

private const val PASTA_IMAGENS_APP = "imagens_app"

private fun arquivoImagemApp(context: Context, chave: String, residencialId: String): File {
    val pasta = File(context.filesDir, PASTA_IMAGENS_APP).apply { mkdirs() }
    return File(pasta, "${chave}_${residencialId}.png")
}

private fun salvarImagemAppDaGaleria(context: Context, uri: Uri, chave: String, residencialId: String): Boolean {
    return try {
        val temp = File(context.cacheDir, "img_app_temp_${System.currentTimeMillis()}")
        context.contentResolver.openInputStream(uri)?.use { i ->
            FileOutputStream(temp).use { o -> i.copyTo(o) }
        } ?: return false
        val bmp = carregarBitmapFotoCorrigido(temp.absolutePath, 1600)
        temp.delete()
        if (bmp == null) return false
        val destino = arquivoImagemApp(context, chave, residencialId)
        FileOutputStream(destino).use { out ->
            bmp.compress(Bitmap.CompressFormat.PNG, 95, out)
        }
        bmp.recycle()
        true
    } catch (_: Exception) {
        false
    }
}

private fun restaurarImagemAppPadrao(context: Context, chave: String, residencialId: String) {
    arquivoImagemApp(context, chave, residencialId).delete()
}

private fun restaurarTodasImagensAppPadrao(context: Context, residencialId: String) {
    listOf("fundo", "logo_inicial", "logo_doc", "assinatura").forEach { chave ->
        restaurarImagemAppPadrao(context, chave, residencialId)
    }
}

private fun carregarBitmapImagemApp(context: Context, chave: String, residencialId: String): Bitmap? {
    val arq = arquivoImagemApp(context, chave, residencialId)
    if (!arq.exists() || arq.length() == 0L) return null
    return try {
        BitmapFactory.decodeFile(arq.absolutePath)
    } catch (_: Exception) {
        null
    }
}
private fun abrirWhatsAppContato(context: Context, telefone: String) {
    val digitos = telefone.replace(Regex("[^0-9]"), "")
    if (digitos.isBlank()) {
        Toast.makeText(context, "Telefone inválido.", Toast.LENGTH_SHORT).show()
        return
    }
    val numeroWa = if (digitos.startsWith("55") && digitos.length >= 12) digitos else "55$digitos"
    try {
        context.startActivity(Intent(Intent.ACTION_VIEW, Uri.parse("https://wa.me/$numeroWa")))
    } catch (_: Exception) {
        Toast.makeText(context, "WhatsApp não disponível.", Toast.LENGTH_SHORT).show()
    }
}
fun formatarMoeda(valor: Double): String = try { NumberFormat.getCurrencyInstance(Locale("pt", "BR")).format(valor) } catch (_: Exception) { "R$ %.2f".format(Locale("pt", "BR"), valor) }
fun formatarNumero(valor: Double): String = if (valor % 1.0 == 0.0) valor.toLong().toString() else "%.2f".format(Locale("pt", "BR"), valor)
fun formatarNumeroSemVirgulaPonto(valor: Double): String = if (valor % 1.0 == 0.0) valor.toLong().toString() else valor.toString()
