## Hi there 👋

```go
type Stack map[string][]string

var me = map[string]any{
	"role":      "Product Engineer",
	"languages": []string{"en_US", "ru_RU"},
	"code":      []string{"Go", "TypeScript"},
	"tech": map[string]Stack{
		"common": {
			"api":    {"REST", "gRPC", "OpenAPI"},
			"db":     {"PostgreSQL", "MongoDB", "Redis", "S3"},
			"devOps": {"Docker", "GitHub Actions"},
			"arch":   {"Clean Architecture", "Microservices"},
		},
		"go": {
			"router":  {"go-chi", "std router"},
			"dbTools": {"sqlc", "pgx", "go-migrate"},
			"obs":     {"Prometheus", "Grafana", "Loki", "Tempo", "OpenTelemetry"},
			"test":    {"testify", "mockery"},
		},
		"ts": {
			"runtime":    {"Bun"},
			"framework":  {"Hono"},
			"validation": {"Zod"},
			"orm":        {"Prisma"},
		},
	},
	"currentFocus": "Building scalable backend systems with strong observability and clean architecture",
	"funFact":      "Ex-Product Designer turned Backend Developer",
}
```

<!--
**rshelekhov/rshelekhov** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->
