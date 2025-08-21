# Playground Monorepo

This is a Yarn workspace monorepo that demonstrates how to organize multiple packages and applications in a single repository.

## Structure

```
playground-monorepo/
├── packages/          # Shared packages and libraries
│   ├── shared/        # Common types and utilities
│   └── utils/         # Utility functions
├── apps/              # Applications
│   └── web/           # Web application
├── package.json       # Root package.json with workspace configuration
├── .yarnrc.yml        # Yarn configuration
└── tsconfig.json      # Root TypeScript configuration
```

## Getting Started

### Prerequisites

- Node.js 18+ 
- Yarn 4.0.0+

### Installation

1. Install dependencies for all workspaces:
   ```bash
   yarn install
   ```

2. Build all packages:
   ```bash
   yarn build
   ```

3. Run development mode:
   ```bash
   yarn dev
   ```

## Available Scripts

- `yarn build` - Build all packages
- `yarn dev` - Start development mode for all packages
- `yarn test` - Run tests across all packages
- `yarn lint` - Lint all packages
- `yarn clean` - Clean build artifacts
- `yarn install:all` - Install dependencies for all workspaces

## Adding New Packages

1. Create a new directory in `packages/` or `apps/`
2. Add a `package.json` with a unique name
3. Run `yarn install` to link the new package

## Package Dependencies

Packages can depend on each other using workspace protocol:
```json
{
  "dependencies": {
    "@playground/shared": "workspace:*"
  }
}
```

## Development Workflow

1. Make changes in any package
2. Build the package: `yarn workspace @playground/shared build`
3. Test the package: `yarn workspace @playground/shared test`
4. All changes are automatically reflected in dependent packages
