DEPS = .env

.PHONY: help all setup launch get-credential shutdown status logs

all: help

help:
	@echo "Usage: make <target>"
	@echo ""
	@echo "Targets:"
	@echo "  make / make help     Show this help"
	@echo "  make setup           Pull latest images defined in compose.yaml"
	@echo "  make launch          Start PlantUML server (HTTP:8080, HTTPS:8443)"
	@echo "  make get-credential  Copy Caddy root certificate to caddy-root.crt"
	@echo "  make shutdown        Stop PlantUML server"
	@echo "  make status          Show container status"
	@echo "  make logs            Show PlantUML server logs"

setup: $(DEPS)
	docker compose pull

launch: $(DEPS)
	docker compose up -d

get-credential: $(DEPS)
	docker compose cp caddy:/data/caddy/pki/authorities/local/root.crt ./caddy-root.crt

shutdown: $(DEPS)
	docker compose down

status: $(DEPS)
	docker compose ps

logs: $(DEPS)
	docker compose logs -f

.env: GNUmakefile
	@ip="$$(hostname -I | awk '{print $$1}')"; \
	if [ -z "$$ip" ]; then \
		ip="$$(ip -4 route get 1.1.1.1 2>/dev/null | awk '{for(i=1;i<=NF;i++) if($$i=="src"){print $$(i+1); exit}}')"; \
	fi; \
	echo "SERVER_IPADDR=$$ip" > $@
