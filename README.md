from pathlib import Path

SHIELDS = "https://" + "img.shields.io/badge/"
STATS = "https://" + "github-readme-stats.vercel.app/api"
SUMMARY = "https://" + "github-profile-summary-cards.vercel.app/api/cards/"


def badge(label: str, logo: str, color: str = "161b22", logo_color: str = "ffffff") -> str:
    encoded = label.replace(" ", "%20")
    url = (
        f"{SHIELDS}{encoded}-{color}"
        f"?style=for-the-badge&logo={logo}&logoColor={logo_color}"
    )
    return f'  <img src="{url}" alt="{label}" />'


sections = [
    (
        "01 / 06 — Languages",
        [
            badge("Python", "python", "161b22", "3776AB"),
            badge("JavaScript", "javascript", "161b22", "F7DF1E"),
            badge("TypeScript", "typescript", "161b22", "3178C6"),
            badge("HTML", "html5", "161b22", "E34F26"),
            badge("CSS", "css", "161b22", "663399"),
            badge("SQL", "postgresql", "161b22", "4169E1"),
        ],
    ),
    (
        "02 / 06 — Libraries & Frameworks",
        [
            badge("React", "react", "161b22", "61DAFB"),
            badge("Next.js", "nextdotjs", "161b22", "FFFFFF"),
            badge("Tailwind CSS", "tailwindcss", "161b22", "06B6D4"),
            badge("FastAPI", "fastapi", "161b22", "009688"),
            badge("Express", "express", "161b22", "FFFFFF"),
            badge("Tortoise ORM", "python", "161b22", "3776AB"),
            badge("WebSockets", "socketdotio", "161b22", "FFFFFF"),
            badge("discord.py", "discord", "161b22", "5865F2"),
            badge("Electron", "electron", "161b22", "47848F"),
        ],
    ),
    (
        "03 / 06 — AI / LLM",
        [
            badge("LangChain", "langchain", "161b22", "1C3C3C"),
            badge("LlamaIndex", "python", "161b22", "FFFFFF"),
            badge("LangGraph", "langchain", "161b22", "FFFFFF"),
            badge("Hugging Face", "huggingface", "161b22", "FFD21E"),
            badge("OpenAI API", "openai", "161b22", "FFFFFF"),
        ],
    ),
    (
        "04 / 06 — Database",
        [
            badge("PostgreSQL", "postgresql", "161b22", "4169E1"),
            badge("MongoDB", "mongodb", "161b22", "47A248"),
        ],
    ),
    (
        "05 / 06 — DevOps",
        [
            badge("Sentry", "sentry", "161b22", "362D59"),
            badge("Prometheus", "prometheus", "161b22", "E6522C"),
            badge("Grafana", "grafana", "161b22", "F46800"),
            badge("Loki", "grafana", "161b22", "F46800"),
            badge("Docker", "docker", "161b22", "2496ED"),
            badge("Kubernetes", "kubernetes", "161b22", "326CE5"),
            badge("Jenkins", "jenkins", "161b22", "D24939"),
        ],
    ),
    (
        "06 / 06 — Infrastructure & Data",
        [
            badge("Redis", "redis", "161b22", "FF4438"),
            badge("Nginx", "nginx", "161b22", "009639"),
            badge("Caddy", "caddy", "161b22", "1F88C0"),
            badge("Traefik", "traefikproxy", "161b22", "24A1C1"),
            badge("Kafka", "apachekafka", "161b22", "FFFFFF"),
            badge("Amazon S3", "amazons3", "161b22", "569A31"),
            badge("Cloudflare R2", "cloudflare", "161b22", "F38020"),
        ],
    ),
]

stats_url = (
    f"{STATS}?username=realarpan&show_icons=true&theme=dark"
    "&hide_border=true&bg_color=0d1117&title_color=58a6ff"
    "&text_color=c9d1d9&icon_color=58a6ff"
)
langs_url = (
    f"{STATS}/top-langs/?username=realarpan&layout=compact&theme=dark"
    "&hide_border=true&bg_color=0d1117&title_color=58a6ff&text_color=c9d1d9"
)
profile_url = (
    f"{SUMMARY}profile-details?username=realarpan&theme=github_dark"
    "&bg_color=0d1117&title_color=c9d1d9&text_color=c9d1d9&icon_color=8b949e"
)

parts = ["## Tech Stack", ""]
for heading, items in sections:
    parts.extend([f"### {heading}", "<p>", *items, "</p>", ""])

parts.extend(
    [
        "<br/>",
        "",
        "## Contributions",
        "",
        '<div align="center">',
        f'  <img src="{stats_url}" alt="GitHub Stats" height="170" />',
        f'  <img src="{langs_url}" alt="Top Languages" height="170" />',
        "</div>",
        "",
        "<br/>",
        "",
        "## Activity",
        "",
        '<div align="center">',
        f'  <img src="{profile_url}" alt="Profile Summary" />',
        "</div>",
        "",
    ]
)

Path("README.md").write_text("\n".join(parts), encoding="utf-8")
