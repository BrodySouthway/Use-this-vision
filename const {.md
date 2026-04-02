const {  
  Client,  
  GatewayIntentBits,  
  SlashCommandBuilder,  
  REST,  
  Routes,  
  Events,  
  EmbedBuilder,  
  ActionRowBuilder,  
  ButtonBuilder,  
  ButtonStyle,  
  ChannelType,  
  PermissionsBitField  
} = require("discord.js");  
  
const discordTranscripts = require("discord-html-transcripts");  
  
// ================= BOT =================  
const client = new Client({  
  intents: [  
    GatewayIntentBits.Guilds,  
    GatewayIntentBits.GuildMembers,  
    GatewayIntentBits.GuildMessages,  
    GatewayIntentBits.MessageContent  
  ]  
});  
  
const TOKEN = "MTQ4NDk4MTEwMjgyMDIwMDYxMQ.GbfBHM.OmOynYLEfGDM7OcWnJTFmcDOdKn77dVSWigMAA";  
const CLIENT_ID = "1484981102820200611";  
  
// ================= CONFIG =================  
let verifyConfig = { roleId: null, pending: new Map() };  
let ticketConfig = { categoryId: null, adminRoleId: null, ticketCount: 0 };  
  
// ================= READY =================  
client.once("ready", () => {  
  console.log(`Bot online as ${client.user.tag}`);  
});  
  
// ================= COMMANDS =================  
const commands = [  
  // SAY  
  new SlashCommandBuilder()  
    .setName("say")  
    .setDescription("Send a message")  
    .addStringOption(o =>  
      o.setName("text").setDescription("Message").setRequired(true)  
    )  
    .addAttachmentOption(o =>  
      o.setName("image").setDescription("Upload image")  
    ),  
  
  // DM  
  new SlashCommandBuilder()  
    .setName("dm")  
    .setDescription("Send DM to user")  
    .addUserOption(o =>  
      o.setName("user").setDescription("User").setRequired(true)  
    )  
    .addStringOption(o =>  
      o.setName("context").setDescription("Message").setRequired(true)  
    )  
    .addAttachmentOption(o =>  
      o.setName("image").setDescription("Optional image")  
    ),  
  
  // KICK  
  new SlashCommandBuilder()  
    .setName("kick")  
    .setDescription("Kick a user")  
    .addUserOption(o => o.setName("user").setDescription("User").setRequired(true))  
    .addStringOption(o => o.setName("reason").setDescription("Reason")),  
  
  // BAN  
  new SlashCommandBuilder()  
    .setName("ban")  
    .setDescription("Ban a user")  
    .addUserOption(o => o.setName("user").setDescription("User").setRequired(true))  
    .addStringOption(o => o.setName("reason").setDescription("Reason")),  
  
  // SOFTBAN  
  new SlashCommandBuilder()  
    .setName("softban")  
    .setDescription("Softban a user")  
    .addUserOption(o => o.setName("user").setDescription("User").setRequired(true))  
    .addStringOption(o => o.setName("reason").setDescription("Reason"))  
    .addStringOption(o => o.setName("time").setDescription("Time in days")),  
  
  // CLEAR  
  new SlashCommandBuilder()  
    .setName("clear")  
    .setDescription("Delete messages")  
    .addIntegerOption(o => o.setName("amount").setDescription("Amount (max 150)").setRequired(true)),  
  
  // ROLE ADD  
  new SlashCommandBuilder()  
    .setName("roleadd")  
    .setDescription("Add a role to a user")  
    .addUserOption(o => o.setName("user").setDescription("User").setRequired(true))  
    .addRoleOption(o => o.setName("role").setDescription("Role").setRequired(true)),  
  
  // ROLE REMOVE  
  new SlashCommandBuilder()  
    .setName("roleremove")  
    .setDescription("Remove a role from a user")  
    .addUserOption(o => o.setName("user").setDescription("User").setRequired(true))  
    .addRoleOption(o => o.setName("role").setDescription("Role").setRequired(true)),  
  
  // MUTE  
  new SlashCommandBuilder()  
    .setName("mute")  
    .setDescription("Mute a user")  
    .addUserOption(o => o.setName("user").setDescription("User").setRequired(true))  
    .addStringOption(o => o.setName("time").setDescription("Time")),  
  
  // AVATAR  
  new SlashCommandBuilder()  
    .setName("avatar")  
    .setDescription("Show user avatar")  
    .addUserOption(o => o.setName("user").setDescription("User")),  
  
  // SERVER ICON  
  new SlashCommandBuilder()  
    .setName("servericon")  
    .setDescription("Show server icon"),  
  
  // SERVER INFO  
  new SlashCommandBuilder()  
    .setName("serverinfo")  
    .setDescription("Show server info"),  
  
  // NICK  
  new SlashCommandBuilder()  
    .setName("nick")  
    .setDescription("Change nickname")  
    .addStringOption(o => o.setName("name").setDescription("New nickname").setRequired(true))  
    .addUserOption(o => o.setName("user").setDescription("User"))  
].map(c => c.toJSON());  
  
// ================= REGISTER COMMANDS =================  
const rest = new REST({ version: "10" }).setToken(TOKEN);  
(async () => {  
  try {  
    console.log("Registering commands...");  
    await rest.put(Routes.applicationCommands(CLIENT_ID), { body: commands });  
    console.log("Commands registered");  
  } catch (err) {  
    console.log(err);  
  }  
})();  
  
// ================= COMMAND HANDLER =================  
client.on(Events.InteractionCreate, async interaction => {  
  if (!interaction.isChatInputCommand()) return;  
  
  // ================= SAY =================  
  if (interaction.commandName === "say") {  
    const text = interaction.options.getString("text");  
    const image = interaction.options.getAttachment("image");  
    const obj = { content: text };  
    if (image) obj.files = [image.url];  
    return interaction.reply(obj);  
  }  
  
  // ================= DM =================  
  if (interaction.commandName === "dm") {  
    const user = interaction.options.getUser("user");  
    const context = interaction.options.getString("context");  
    const image = interaction.options.getAttachment("image");  
    const embed = new EmbedBuilder().setColor("000000").setDescription(context);  
    const obj = { embeds: [embed] };  
    if (image) obj.files = [image.url];  
    try { await user.send(obj); interaction.reply({ content: "Sent", ephemeral: true }); }  
    catch { interaction.reply({ content: "User DMs closed", ephemeral: true }); }  
  }  
  
  // ================= ROLE ADD =================  
  if (interaction.commandName === "roleadd") {  
    const user = interaction.options.getUser("user");  
    const role = interaction.options.getRole("role");  
    const member = await interaction.guild.members.fetch(user.id);  
    await member.roles.add(role);  
    interaction.reply({ content: "Role added", ephemeral: true });  
  }  
  
  // ================= ROLE REMOVE =================  
  if (interaction.commandName === "roleremove") {  
    const user = interaction.options.getUser("user");  
    const role = interaction.options.getRole("role");  
    const member = await interaction.guild.members.fetch(user.id);  
    await member.roles.remove(role);  
    interaction.reply({ content: "Role removed", ephemeral: true });  
  }  
  
  // ================= NICK =================  
  if (interaction.commandName === "nick") {  
    const newName = interaction.options.getString("name");  
    let member = interaction.member;  
    const userOption = interaction.options.getUser("user");  
    if (userOption) member = await interaction.guild.members.fetch(userOption.id);  
    await member.setNickname(newName);  
    interaction.reply({ content: "Nickname updated", ephemeral: true });  
  }  
  
  // ================= AVATAR =================  
  if (interaction.commandName === "avatar") {  
    const userOption = interaction.options.getUser("user") || interaction.user;  
    const embed = new EmbedBuilder()  
      .setColor("000000")  
      .setTitle(userOption.username)  
      .setImage(userOption.displayAvatarURL({ dynamic: true, size: 1024 }));  
    interaction.reply({ embeds: [embed] });  
  }  
  
  // ================= SERVER ICON =================  
  if (interaction.commandName === "servericon") {  
    const embed = new EmbedBuilder()  
      .setColor("000000")  
      .setTitle(interaction.guild.name)  
      .setImage(interaction.guild.iconURL({ dynamic: true, size: 1024 }));  
    interaction.reply({ embeds: [embed] });  
  }  
  
  // ================= SERVER INFO =================  
  if (interaction.commandName === "serverinfo") {  
    const guild = interaction.guild;  
    const owner = await guild.fetchOwner();  
    const embed = new EmbedBuilder()  
      .setColor("000000")  
      .setTitle(guild.name)  
      .setThumbnail(guild.iconURL({ dynamic: true }))  
      .addFields(  
        { name: "Owner", value: `${owner}`, inline: true },  
        { name: "Members", value: `${guild.memberCount}`, inline: true },  
        { name: "Bots", value: `${guild.members.cache.filter(m => m.user.bot).size}`, inline: true },  
        { name: "Roles", value: `${guild.roles.cache.size}`, inline: true },  
        { name: "Categories", value: `${guild.channels.cache.filter(c => c.type === ChannelType.GuildCategory).size}`, inline: true },  
        { name: "Text Channels", value: `${guild.channels.cache.filter(c => c.type === ChannelType.GuildText).size}`, inline: true },  
        { name: "Voice Channels", value: `${guild.channels.cache.filter(c => c.type === ChannelType.GuildVoice).size}`, inline: true },  
        { name: "Emojis", value: `${guild.emojis.cache.size}`, inline: true },  
        { name: "Verification Level", value: `${guild.verificationLevel}`, inline: true },  
        { name: "Boosts", value: `${guild.premiumSubscriptionCount}`, inline: true },  
        { name: "Created At", value: `${guild.createdAt.toDateString()}`, inline: true },  
        { name: "Server Description", value: guild.description || "None" }  
      );  
    interaction.reply({ embeds: [embed] });  
  }  
  
});  
  
client.login(TOKEN);  
