require("dotenv").config();
const { Client, GatewayIntentBits, EmbedBuilder } = require("discord.js");

const client = new Client({
  intents: [
    GatewayIntentBits.Guilds,
    GatewayIntentBits.GuildMessages,
    GatewayIntentBits.MessageContent,
    GatewayIntentBits.GuildMembers,
    GatewayIntentBits.GuildVoiceStates
  ],
});

const prefix = process.env.PREFIX || "!";

// ================= READY =================
client.once("ready", () => {
  console.log(`✅ DonutSMP Builders is online as ${client.user.tag}`);
});

// ================= WELCOME =================
client.on("guildMemberAdd", (member) => {
  const channel = member.guild.channels.cache.find(
    (c) => c.name === "welcome"
  );
  if (!channel) return;

  channel.send(`👋 Welcome ${member.user.tag} to **DonutSMP Builders**!`);
});

// ================= COMMANDS =================
client.on("messageCreate", async (message) => {
  if (message.author.bot) return;
  if (!message.content.startsWith(prefix)) return;

  const args = message.content.slice(prefix.length).trim().split(/ +/);
  const cmd = args.shift().toLowerCase();

  // 🏓 PING
  if (cmd === "ping") {
    message.reply("🏓 Pong!");
  }

  // ⚔️ BAN
  if (cmd === "ban") {
    if (!message.member.permissions.has("BanMembers"))
      return message.reply("❌ No permission");

    const user = message.mentions.members.first();
    if (!user) return message.reply("Mention a user");

    user.ban();
    message.channel.send("✅ User banned");
  }

  // 🔨 KICK
  if (cmd === "kick") {
    if (!message.member.permissions.has("KickMembers"))
      return message.reply("❌ No permission");

    const user = message.mentions.members.first();
    if (!user) return message.reply("Mention a user");

    user.kick();
    message.channel.send("✅ User kicked");
  }

  // ⚠️ WARN
  if (cmd === "warn") {
    const user = message.mentions.users.first();
    if (!user) return message.reply("Mention a user");

    message.channel.send(`⚠️ ${user.tag} has been warned`);
  }

  // 🎫 TICKET
  if (cmd === "ticket") {
    const channel = await message.guild.channels.create({
      name: `ticket-${message.author.username}`,
      type: 0,
    });

    channel.send(`🎫 Ticket created for ${message.author}`);
    message.reply("Ticket created!");
  }

  // 🎁 GIVEAWAY (simple)
  if (cmd === "giveaway") {
    message.channel.send("🎁 Giveaway started! React 🎉 to join!");

    setTimeout(async () => {
      const fetched = await message.fetch();
      const reactions = fetched.reactions.cache.get("🎉");
      if (!reactions) return;

      const users = await reactions.users.fetch();
      const validUsers = users.filter((u) => !u.bot);

      const winner = validUsers.random();
      if (winner) {
        message.channel.send(`🏆 Winner: ${winner.tag}`);
      }
    }, 15000);
  }
});

// ================= LOGIN =================
client.login(process.env.TOKEN);