.PHONY: b bh d dv r backend-build frontend-build

# compose build
b: 
	docker compose -f compose.yml -f compose.dev.yml up --build

# compose build hidden
bh:
	docker compose -f compose.yml -f compose.dev.yml up --build -d

# build backend
backend-build:
	docker compose -f compose.yml up -d --force-recreate backend

# build frontend
frontend-build:
	docker compose -f compose.yml up -d --force-recreate frontend

# up
u: 
	docker compose up

# stop
s:
	docker compose stop

# down
d: 
	docker compose down

# down with volume
dv:
	docker compose down -v

# restart
r: dv b 

# restart hidden
rh: dv bh 
