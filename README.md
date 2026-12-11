const { Telegraf, Markup } = require("telegraf");

// ১. আপনার BotFather থেকে পাওয়া বট টোকেন এখানে বসান
const BOT_TOKEN = "9181242612:AAGJpiSs-HatOr3kVgaOfRYbU6bo80yHrAg";

// ২. আপনার ওয়েবসাইট / Web App লিংক (নতুন ফ্রি লিংক পেলে এখানে বদলে দেবেন)
const SITE_URL = "https://fascinating-snickerdoodle-c70d32.netlify.app/";

const bot = new Telegraf(BOT_TOKEN);

// ইউজারদের তথ্য সংরক্ষণের জন্য সাময়িক স্টোরেজ
const users = new Map();

function getUser(ctx) {
  const userId = String(ctx.from.id);
  if (!users.has(userId)) {
    users.set(userId, {
      id: userId,
      name: ctx.from.first_name || "User",
      balance: 0,
      referrals: 0,
      claimedTasks: []
    });
  }
  return users.get(userId);
}

// নিচের মূল কিবোর্ড মেনু
function mainMenu() {
  return Markup.keyboard([
    ["🎯 Tasks", "🎁 Offers"],
    ["👥 Referral", "💰 Balance"],
    ["🌐 Website / Web App"]
  ]).resize();
}

// /start কমান্ড এবং রেফারেল সিস্টেম
bot.start((ctx) => {
  const user = getUser(ctx);
  const refCode = ctx.startPayload;

  if (refCode && refCode !== user.id && !user.invitedBy) {
    user.invitedBy = refCode;
    const inviter = users.get(refCode);
    if (inviter) {
      inviter.referrals += 1;
      inviter.balance += 10;
    }
  }

  ctx.reply(
    `✨ স্বাগতম, ${user.name}!\n\n` +
    `🔗 আমাদের অফিসিয়াল লিংক:\n${SITE_URL}\n\n` +
    `নিচের বাটনগুলো থেকে Tasks, Offers, Referral অথবা Balance ব্যবহার করুন।`,
    Markup.inlineKeyboard([
      [Markup.button.url("🚀 ওয়েবসাইট ওপেন করুন", SITE_URL)]
    ])
  ).then(() => {
    ctx.reply("মূল মেনু:", mainMenu());
  });
});

// Tasks বাটন
bot.hears("🎯 Tasks", (ctx) => {
  ctx.reply(
    "📌 আজকের টাস্কসমূহ:\n" +
    "• নিচের লিংকে গিয়ে ওয়েবসাইট ভিজিট করুন (+5 পয়েন্ট)\n" +
    "• কাজ শেষ হলে 'Claim Reward' বাটনে চাপ দিন",
    Markup.inlineKeyboard([
      [Markup.button.url("🌐 টাস্ক লিংক খুলুন", SITE_URL)],
      [Markup.button.callback("✅ Claim Reward (+5)", "claim_task_1")]
    ])
  );
});

bot.action("claim_task_1", (ctx) => {
  const user = getUser(ctx);
  if (user.claimedTasks.includes("task_1")) {
    return ctx.answerCbQuery("আপনি এই টাস্কের রিওয়ার্ড আগেই নিয়েছেন!", { show_alert: true });
  }
  user.claimedTasks.push("task_1");
  user.balance += 5;
  ctx.editMessageText(
    `🎉 দারুণ! টাস্ক সম্পন্ন হয়েছে।\n💰 আপনার বর্তমান ব্যালেন্স: ${user.balance} পয়েন্ট`
  );
});

// Offers বাটন
bot.hears("🎁 Offers", (ctx) => {
  ctx.reply(
    `🎁 বিশেষ অফার ও আপডেট লিংক:\n${SITE_URL}`,
    Markup.inlineKeyboard([
      [Markup.button.url("🔥 অফার দেখুন", SITE_URL)]
    ])
  );
});

// Referral বাটন
bot.hears("👥 Referral", (ctx) => {
  const user = getUser(ctx);
  const username = ctx.botInfo.username;
  const referralLink = `https://t.me/${username}?start=${user.id}`;

  ctx.reply(
    `👥 আপনার রেফারেল ড্যাশবোর্ড:\n` +
    `• মোট রেফারেল: ${user.referrals} জন\n` +
    `• আপনার রেফারেল লিংক:\n${referralLink}`
  );
});

// Balance বাটন
bot.hears("💰 Balance", (ctx) => {
  const user = getUser(ctx);
  ctx.reply(
    `💰 আপনার ব্যালেন্স বিবরণ:\n` +
    `• নাম: ${user.name}\n` +
    `• ব্যালেন্স: ${user.balance} পয়েন্ট\n` +
    `• মোট রেফারেল: ${user.referrals} জন`
  );
});

// Website / Web App বাটন
bot.hears("🌐 Website / Web App", (ctx) => {
  ctx.reply(
    "নিচের বাটনে চাপ দিয়ে সরাসরি ওয়েব অ্যাপ ওপেন করুন:",
    Markup.inlineKeyboard([
      [Markup.button.webApp("📱 Open Web App", SITE_URL)]
    ])
  );
});

bot.launch();
console.log("✅ Telegram Bot চালু হয়েছে! লিংক:", SITE_URL);

process.once("SIGINT", () => bot.stop("SIGINT"));
process.once("SIGTERM", () => bot.stop("SIGTERM"));
