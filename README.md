# PaySplit

PaySplit helps people decide where their salary goes before payday. Members set up savings wallets and bank beneficiaries, then choose how much each one receives when a salary arrives.

## How a split works

Suppose a member receives ₦300,000 and has three active rules.

| Priority | Destination      | Rule          |   Amount |
| -------- | ---------------- | ------------- | -------: |
| 1        | Rent beneficiary | Fixed payment | ₦100,000 |
| 2        | Emergency wallet | 20% of salary |  ₦60,000 |
| 3        | Family support   | 10% of salary |  ₦30,000 |

PaySplit allocates ₦190,000 and leaves ₦110,000 in the salary account. Each percentage uses the original salary. If a rule needs more than the available balance, PaySplit skips it and continues to the next rule. Members can use **Run Now** to revisit eligible rules.

## Applications

| Workspace                  | Purpose                                                      | Local address                                     |
| -------------------------- | ------------------------------------------------------------ | ------------------------------------------------- |
| [Member app](apps/web)     | Salary setup, split rules, wallets, transfers and statements | [localhost:3000](http://localhost:3000)           |
| [Staff portal](apps/admin) | Identity reviews, member support and activity logs           | [localhost:3001](http://localhost:3001)           |
| [API](apps/api)            | Authentication, payment processing and ledger operations     | [localhost:4000/docs](http://localhost:4000/docs) |

The two Next.js apps share [UI components](packages/ui) and [API contracts](packages/contracts). The Hono API uses the [domain package](packages/domain) for split calculations and the [database package](packages/db) for schema definitions and migrations.

## Local development

Install Node.js 22 or newer and the pnpm version pinned in [package.json](package.json). On Windows, use a short checkout path such as `C:\dev\paysplit`.

```sh
git clone https://github.com/xsthar/paysplit.git
cd paysplit
pnpm install --frozen-lockfile
```

Review [.env.example](.env.example) and the [configuration guide](docs/KEYS.md). Use test credentials, an isolated development database and local application URLs. Set `NEXT_PUBLIC_API_URL` explicitly for both frontends before starting them.

```sh
pnpm secrets:set
pnpm secrets:check
```

Confirm that `DATABASE_URL` points to your development database before applying migrations.

```sh
pnpm db:migrate
pnpm dev
```

## Checks

| Command                            | Purpose                            |
| ---------------------------------- | ---------------------------------- |
| `pnpm lint`                        | Check formatting and lint rules    |
| `pnpm typecheck`                   | Check TypeScript across workspaces |
| `pnpm --filter @paysplit/api test` | Run the API test suite             |
| `pnpm test`                        | Run all workspace tests            |
| `pnpm build`                       | Build the applications             |

Database tests skip when the test process has no `DATABASE_URL`. Use an isolated test database for those cases.

## Further reading

- [Data model and ledger](docs/DATA-MODEL.md)
- [Technology choices](docs/TOOL-CHOICES.md)
- [Workspace dependencies](DEPENDENCIES.md)
