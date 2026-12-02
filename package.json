const express = require('express');
const cors = require('cors');
const OpenAI = require('openai');
require('dotenv').config();

const app = express();

app.use(cors());
app.use(express.json());

const openai = new OpenAI({
    apiKey: process.env.OPENAI_API_KEY
});

// Sunucu kontrolü
app.get('/', (req, res) => {
    res.send('CodeMind yapay zekâ sunucusu çalışıyor! 💙');
});

// Yapay zekâ işlemleri
app.post('/assist', async (req, res) => {
    try {
        const { prompt, language, task, targetLanguage } = req.body;

        if (!prompt) {
            return res.status(400).json({
                error: 'Bir kod veya istek yazmalısın.'
            });
        }

        let instructions = '';

        if (task === 'generate') {
            instructions = `
            Sen CodeMind kodlama asistanısın.
            ${language} dilinde kod oluştur.
            Kodları başlangıç seviyesindeki öğrencilere uygun yaz.
            Kodun çalışma mantığını Türkçe ve adım adım açıkla.
            `;
        }

        else if (task === 'debug') {
            instructions = `
            Sen CodeMind hata bulma asistanısın.
            Verilen kodu incele.
            Hataları bul ve düzeltilmiş kodu yaz.
            Hataların nedenlerini Türkçe açıkla.
            `;
        }

        else if (task === 'explain') {
            instructions = `
            Sen CodeMind kod öğretmenisin.
            Verilen kodun ne işe yaradığını açıkla.
            Kodun satırlarını başlangıç seviyesindeki öğrencilere
            uygun şekilde Türkçe anlat.
            `;
        }

        else if (task === 'convert') {
            instructions = `
            Sen CodeMind kod dönüştürme asistanısın.
            Verilen kodu ${targetLanguage} diline dönüştür.
            Dönüştürülmüş kodu yaz.
            Kodun çalışma mantığını Türkçe açıkla.
            `;
        }

        else {
            return res.status(400).json({
                error: 'Geçersiz işlem türü.'
            });
        }

        const response = await openai.responses.create({
            model: 'gpt-6-luna',
            instructions: instructions,
            input: prompt
        });

        res.json({
            success: true,
            result: response.output_text
        });

    } catch (error) {
        console.error('Yapay zekâ hatası:', error.message);
        console.error('Hata ayrıntısı:', error);

        res.status(500).json({
            error: 'İşlem başarısız oldu. API ayarlarını kontrol et.'
        });
    }
});

// Sunucuyu başlat
const PORT = 3000;

app.listen(PORT, () => {
    console.log(`CodeMind sunucusu http://localhost:${PORT} adresinde çalışıyor.`);
});
