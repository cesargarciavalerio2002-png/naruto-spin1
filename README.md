
import discord
import random
import os

# PROBABILIDADES DE LOS CLANES

clanes = {
    "Aburame": 10,
    "Akimichi": 20,
    "Chinoike": 5,
    "Chiyo": 5,
    "Darui": 10,
    "Deidara": 3,
    "Fūma": 25,
    "Hatake": 10,
    "Hoshigaki": 3,
    "Hyuga": 2,
    "Hozuki": 4,
    "Inuzuka": 20,
    "Kaguya": 2,
    "Kaze": 3,
    "Lee": 7,
    "Namikaze": 3,
    "Nara": 10,
    "Sarutobi": 8,
    "Senju": 1,
    "Shimura": 20,
    "Terumi": 8,
    "Tsuchi": 3,
    "Uchiha": 1,
    "Uzumaki": 1,
    "Yamanaka": 10,
    "Yuki": 7,
    "Kido": 5
}

# SIN CLAN: 50% EXACTO

clanes["Sin clan"] = sum(clanes.values())

# DESCRIPCIONES

descripciones = {
    "Aburame": "Linaje especializado en el control de insectos.",
    "Akimichi": "Linaje capaz de modificar el tamaño de su cuerpo.",
    "Chinoike": "Portadores del Ketsuryugan.",
    "Chiyo": "Linaje especializado en marionetas.",
    "Darui": "Linaje asociado al elemento tormenta.",
    "Deidara": "Linaje asociado al elemento explosivo.",
    "Fūma": "Linaje shinobi de gran tradición.",
    "Hatake": "Linaje reconocido por su talento ninja.",
    "Hoshigaki": "Linaje de características similares a los tiburones.",
    "Hyuga": "Portadores del Byakugan.",
    "Hozuki": "Linaje capaz de licuar su cuerpo.",
    "Inuzuka": "Linaje vinculado a compañeros caninos.",
    "Kaguya": "Portadores del Shikotsumyaku.",
    "Kaze": "Linaje asociado al dominio del viento.",
    "Lee": "Linaje especializado en taijutsu.",
    "Namikaze": "Linaje de gran potencial shinobi.",
    "Nara": "Especialistas en la manipulación de sombras.",
    "Sarutobi": "Linaje de gran tradición y versatilidad.",
    "Senju": "Linaje legendario de gran vitalidad.",
    "Shimura": "Linaje de larga tradición shinobi.",
    "Terumi": "Linaje asociado a elementos avanzados.",
    "Tsuchi": "Linaje asociado al elemento tierra.",
    "Uchiha": "Portadores del Sharingan.",
    "Uzumaki": "Linaje de gran vitalidad y técnicas de sellado.",
    "Yamanaka": "Especialistas en técnicas mentales.",
    "Yuki": "Portadores del elemento hielo.",
    "Kido": "Linaje con características y habilidades arácnidas.",
    "Sin clan": "No perteneces a ningún linaje hereditario. Tu potencial dependerá de tu propio desarrollo."
}

# IMAGENES DE LOS CLANES
# Introduce enlaces directos a tus imagenes o GIF.

imagenes = {
    "Aburame": "",
    "Akimichi": "",
    "Chinoike": "",
    "Chiyo": "",
    "Darui": "",
    "Deidara": "",
    "Fūma": "",
    "Hatake": "",
    "Hoshigaki": "",
    "Hyuga": "",
    "Hozuki": "",
    "Inuzuka": "",
    "Kaguya": "",
    "Kaze": "",
    "Lee": "",
    "Namikaze": "",
    "Nara": "",
    "Sarutobi": "",
    "Senju": "",
    "Shimura": "",
    "Terumi": "",
    "Tsuchi": "",
    "Uchiha": "",
    "Uzumaki": "",
    "Yamanaka": "",
    "Yuki": "",
    "Kido": "",
    "Sin clan": ""
}

# CONFIGURACION DEL BOT

intents = discord.Intents.default()
intents.message_content = True

bot = discord.Client(intents=intents)

@bot.event
async def on_ready():
    print(f"{bot.user} conectado correctamente")

@bot.event
async def on_message(message):

    if message.author.bot:
        return

    comando = message.content.lower().strip()

    if comando in ("spin clan", "-spin clan"):

        clan = random.choices(
            list(clanes.keys()),
            weights=list(clanes.values()),
            k=1
        )[0]

        peso = clanes[clan]

        probabilidad = peso / sum(clanes.values()) * 100

        # SISTEMA DE RAREZAS

        if clan == "Sin clan":
            rareza = "Sin linaje"
            color = 0x95A5A6

        elif peso == 1:
            rareza = "Legendario"
            color = 0xFFD700

        elif peso <= 3:
            rareza = "Épico"
            color = 0x9B59B6

        elif peso <= 10:
            rareza = "Poco común"
            color = 0x3498DB

        else:
            rareza = "Común"
            color = 0x2ECC71

        nombre = (
            "SIN CLAN" if clan == "Sin clan"
            else f"CLAN {clan.upper()}"
        )

        embed = discord.Embed(
            title="🍥 HERENCIA SHINOBI 🍥",
            description=(
                "━━━━━━━━━━━━━━━━━━\n\n"
                f"## ✦ {nombre}\n\n"
                f"*{rareza}*\n\n"
                f"{descripciones[clan]}\n\n"
                "━━━━━━━━━━━━━━━━━━"
            ),
            color=color
        )

        embed.add_field(
            name="🎲 Probabilidad",
            value=f"{probabilidad:.3f}%",
            inline=True
        )

        embed.add_field(
            name="✦ Rareza",
            value=rareza,
            inline=True
        )

        if imagenes.get(clan):
            embed.set_image(url=imagenes[clan])

        embed.set_footer(
            text="Spin Naruto | Sistema de clanes"
        )

        await message.channel.send(embed=embed)

# INICIAR BOT

bot.run(os.environ["DISCORD_TOKEN"])
