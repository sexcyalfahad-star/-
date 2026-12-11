const { Telegraf, Markup } = require("telegraf");

// এখানে আপনার BotFather থেকে পাওয়া বট টোকেন বসান
const BOT_TOKEN = "9181242612:AAGJpiSs-HatOr3kVgaOfRYbU6bo80yHrAg";

// এখানে আপনার নতুন ফ্রি হোস্টিংয়ের লিংক বসান (যেমন Cloudflare Pages বা Vercel লিংক)
const WEB_APP_URL = "https://your-new-link.pages.dev";

const bot = new Telegraf(BOT_TOKEN);

// ইউজার ডাটা রাখার জন্য সিম্পল স্টোরেজ (পরে Neon Postgres-এ নিতে পারবেন)
const users = new Map();

function getUser(ctx) {
  const id = String(ctx.from.id);
  if (!users.has(id)) {
    users.set(id, {
      id,
      name: ctx.from.first_name || "User",
      balance: 0,
      referrals: 0,
      completedTasks: []
    });
  }
  return users.get(id);
}

// মূল মেনু বাটন
function mainMenu() {
  return Markup.keyboard([
    ["🎯 Tasks", "🎁 Offers"],
    ["👥 Referral", "💰 Balance"],
    ["🌐 Open Web App"]
  ]).resize();
}

// /start কমান্ড + রেফারেল হ্যান্ডলিং
bot.start((ctx) => {
  const user = getUser(ctx);
  const payload = ctx.startPayload;

  if (payload && payload !== user.id && !user.referredBy) {
    user.referredBy = payload;
    const inviter = users.get(payload);
    if (inviter) {
      inviter.referrals += 1;
      inviter.balance += 10; // রেফারেল বোনাস উদাহরণ
    }
  }

  ctx.reply(
    `স্বাগতম ${user.name}! 👋\nনিচের মেনু থেকে Tasks, Offers, Referral অথবা Balance চেক করুন।`,
    mainMenu()
  );
});

// Tasks মেনু
bot.hears("🎯 Tasks", (ctx) => {
  const user = getUser(ctx);
  ctx.reply(
    "📋 উপলব্ধ টাস্কসমূহ:\n1. ওয়েব অ্যাপ ভিজিট করুন (+5 পয়েন্ট)\n2. চ্যানেল/অফার চেক করুন (+10 পয়েন্ট)",
    Markup.inlineKeyboard([
      [Markup.button.url("🌐 টাস্ক লিংক খুলুন", WEB_APP_URL)],
      [Markup.button.callback("✅ টাস্ক ১ কমপ্লিট দাবি করুন", "claim_task_1")]
    ])
  );
});

bot.action("claim_task_1", (ctx) => {
  const user = getUser(ctx);
  if (user.completedTasks.includes("task_1")) {
    return ctx.answerCbQuery("এই টাস্কটি আপনি আগেই নিয়েছেন!", { show_alert: true });
  }
  user.completedTasks.push("task_1");
  user.balance += 5;
  ctx.editMessageText(`🎉 অভিনন্দন! টাস্ক ১ সম্পন্ন হয়েছে। বর্তমান ব্যালেন্স: ${user.balance} পয়েন্ট।`);
});

// Offers মেনু
bot.hears("🎁 Offers", (ctx) => {
  ctx.reply(
    "🎁 চলমান অফার ও লিংকসমূহ:",
    Markup.inlineKeyboard([
      [Markup.button.url("🔥 অফার পেজ ওপেন করুন", WEB_APP_URL)]
    ])
  );
});

// Referral মেনু
bot.hears("👥 Referral", (ctx) => {
  const user = getUser(ctx);
  const botUsername = ctx.botInfo.username;
  const refLink = `https://t.me/${botUsername}?start=${user.id}`;

  ctx.reply(
    `👥 আপনার রেফারেল তথ্য:\n• মোট রেফারেল: ${user.referrals}\n• আপনার রেফারেল লিংক:\n${refLink}`
  );
});

// Balance মেনু
bot.hears("💰 Balance", (ctx) => {
  const user = getUser(ctx);
  ctx.reply(
    `💰 আপনার অ্যাকাউন্ট ব্যালেন্স:\n• ইউজার আইডি: ${user.id}\n• ব্যালেন্স: ${user.balance} পয়েন্ট\n• রেফারেল: ${user.referrals}`
  );
});

// Web App / লিংক বাটন
bot.hears("🌐 Open Web App", (ctx) => {
  ctx.reply(
    "নিচের বাটনে চাপ দিয়ে ওয়েব অ্যাপ/লিংক ওপেন করুন:",
    Markup.inlineKeyboard([
      [Markup.button.webApp("🚀 ওপেন করুন", WEB_APP_URL)]
    ])
  );
});

bot.launch();
console.log("Bot is running...");

process.once("SIGINT", () => bot.stop("SIGINT"));
process.once("SIGTERM", () => bot.stop("SIGTERM"));
