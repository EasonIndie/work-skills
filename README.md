# NacosDB - openClaw Skills Database Component

Nacos-configured database client with confirmation mechanism.

## Features

- Connect to MySQL databases via Nacos configuration center
- Automatic SQL type detection (SELECT/INSERT/UPDATE/DELETE)
- Password confirmation for write operations
- Factory pattern for easy database type extension

## Installation

```bash
pip install nacos-db
```

## Configuration

### Environment Variables

```bash
export NACOS_SERVER_ADDR=localhost:8848
export NACOS_NAMESPACE=your_namespace
export NACOS_ACCESS_KEY=your_access_key
export NACOS_SECRET_KEY=your_secret_key
```

### Nacos Config Format

Create a config in Nacos with:
- **dataId**: `db_{database_name}` (prefix "db_" + database name)
- **group**: database name
- **format**: YAML

```yaml
host: 192.168.1.100
port: 3306
user: root
password: db_password
confirm_password: operation_confirm_password
database: mydb
```

## Usage

```python
import asyncio
from nacos_db import NacosDBClient

async def main():
    async with NacosDBClient() as client:
        # Query (no confirmation needed)
        rows = await client.query('mydb', 'SELECT * FROM users')

        # Update (requires confirmation password)
        await client.update(
            'mydb',
            'UPDATE users SET status = ? WHERE id = ?',
            params=('inactive', 123),
            confirm_password='your_password'
        )

asyncio.run(main())
```

## License

MIT