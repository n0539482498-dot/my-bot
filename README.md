const { Client, LocalAuth } = require('whatsapp-web.js');
const qrcode = require('qrcode-terminal');

const client = new Client({
    authStrategy: new LocalAuth(),
    puppeteer: {
        handleSIGINT: false,
        args: ['--no-sandbox', '--disable-setuid-sandbox']
    }
});

client.on('qr', (qr) => {
    console.log('--- SCAN THIS QR CODE ---');
    qrcode.generate(qr, { small: true });
});

client.on('ready', () => {
    console.log('הבוט מחובר למספר 0539482498!');
});

client.on('message', async (msg) => {
    if (msg.body.toLowerCase() === 'היי') {
        msg.reply('היי! אני הבוט האישי שלך.');
    }
});

client.initialize();
