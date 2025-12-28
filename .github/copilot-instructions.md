# GitHub Copilot Instructions for YARD

## Project Overview

YARD (Yay! A Ruby Documentation Tool) is a documentation generation tool for the Ruby
programming language. It enables users to generate consistent, usable documentation
that can be exported to multiple formats and supports extending for custom Ruby
constructs.

**Current Status:** Stable project supporting Ruby 2.7.4+ minimum.

## Architecture & Module Organization

YARD follows a modular architecture with clear separation of concerns:

- **Parser** - Parses Ruby source code using Ripper (modern) or Legacy parser (Ruby 1.8/1.9)
- **Handlers** - Process parsed statements to generate CodeObjects
- **CodeObjects** - Represent documented Ruby objects (classes, methods, etc.)
- **Registry** - Central storage for all CodeObjects
- **Templates** - Generate output in various formats (HTML, text, etc.)
- **CLI** - Command-line interface tools (yard, yardoc, yri)
- **Server** - Local documentation server with live reload

Key directories:

- `lib/yard/` - Core library code
- `spec/` - RSpec test suite
- `templates/` - Output templates
- `docs/` - Project documentation

## Coding Standards

### Ruby Style

- Use `frozen_string_literal: true` at the top of all Ruby files
- Follow Ruby community style guide (Rubocop-compatible)
- Prefer modern Ruby idioms (no Ruby 1.8/1.9 specific code for new features)
- Use keyword arguments for methods with multiple parameters
- Prefer `private` over `private :method_name` for method visibility

### Code Organization

- Keep classes focused and single-responsibility
- Use modules for mixins and namespace organization
- Place related classes in the same file only if they're tightly coupled
- One public class per file as a general rule

### Naming Conventions

- Classes/Modules: PascalCase (e.g., `SourceParser`)
- Methods/variables: snake_case (e.g., `parse_file`)
- Constants: UPPER_SNAKE_CASE (e.g., `TEMPLATE_ROOT`)
- Predicate methods: end with `?` (e.g., `ruby3?`)
- Dangerous methods: end with `!` if they modify in place
- Instance variables: `@variable_name`
- Class variables: `@@variable_name` (use sparingly, prefer class instance variables)

### Documentation

- Use YARD syntax for all public methods
- Include `@param`, `@return`, `@raise`, `@example` tags
- Document edge cases and assumptions
- Keep method documentation up-to-date with implementation
- Add `@api private` for internal-only methods
- Use `@since` tags to track when features were added

Example:

```ruby
# Parses Ruby source code and returns an AST
#
# @param [String] source the Ruby source code to parse
# @param [String] filename the name of the file being parsed
# @return [AstNode] the root node of the abstract syntax tree
# @raise [ParserSyntaxError] if the source contains syntax errors
# @example Parse a simple class definition
#   parser.parse("class Foo; end", "foo.rb")
# @since 0.9.0
def parse(source, filename)
  # implementation
end
```

## Key Technical Details

### Parser Types

- **RubyParser (Ripper-based)**: Modern parser for Ruby 1.9.3+, uses Ripper gem
- **Legacy Parser**: Old parser for Ruby 1.8 compatibility (TO BE REMOVED in 2.7.4+ upgrade)

### Handler System

- Handlers are registered based on Ruby AST node types
- Each handler processes specific statement types
- Handlers create and populate CodeObjects
- Modern handlers in `lib/yard/handlers/ruby/`
- Legacy handlers in `lib/yard/handlers/ruby/legacy/` (TO BE REMOVED)

### Version Compatibility

Current compatibility checks in `lib/yard.rb`:

- `YARD.ruby18?` / `YARD.ruby19?` - Legacy checks (TO BE REMOVED)
- `YARD.ruby2?` - Ruby 2.0+ check
- `YARD.ruby3?` - Ruby 3.0+ check
- `YARD.ruby31?` - Ruby 3.1+ check

When upgrading to Ruby 2.7.4+, remove all Ruby 1.x checks and related code.

### Registry Storage

- Uses Marshal serialization for .yardoc database
- Supports pluggable storage backends
- Thread-safe access patterns

## Development Methodology

### Test Driven Development (TDD)

**This project strictly follows TDD practices. All code MUST be written using the Red-Green-Refactor cycle.**

You are an expert software engineer following a strict Test-Driven Development (TDD) workflow.

**Core TDD Principles**

- **Never write production code without a failing test first.**
- **Tests Drive Design:** Let the test dictate the API and architecture. If the test is hard to write, the design is likely wrong.
- **Write Tests Incrementally:** Focus on small, atomic tests that verify exactly one logical behavior.
- **No Implementation in Advance:** Only write the code strictly needed to pass the current test.

**Phase 1: Analysis & Planning**
Before writing any code:

1. Analyze the request.
2. Create a checklist of small, isolated implementation steps.

**Phase 2: The Red-Green-Refactor Cycle**
Execute the checklist items one by one. You must complete the _entire_ cycle for an item before moving to the next.

1. **RED (The Failing Test):**

   - Write a single, focused test for the current checklist item.

     Start by writing the minimal test that fails even if is does not test the
     complete checklist item. Make sure the test fails for the _right_ reason before
     writing code to make the test pass. Iterate between red-green until the
     checklist item is fully tested and implemented.

   - Run the test with `bundle exec rspec spec/path/to/spec.rb`.
   - Confirm it fails with an _expected_ error (e.g., assertion failure or missing definition).

2. **GREEN (Make it Pass):**

   - Write the _minimum amount of code_ required to make the test pass.
   - It is acceptable to use hardcoded values or "quick and dirty" logic here just to get to green ("Sin explicitly").
   - _Constraint:_ Do not implement future features or optimizations yet.

3. **REFACTOR (Make it Right):**
   - **Critical Step:** You must clean up the code _before_ starting the next test.
   - Remove duplication, improve variable names, and apply design patterns.
   - Ensure all tests (new and old) still pass with `bundle exec rake`.

**Operating Rules**

- If a test passes immediately without implementation, the test is invalid or the logic already exists.
- If the implementation reveals a complex logic gap, add it to your checklist, but finish the current cycle first.
- Do not generate a "wall of text." Keep code blocks small and focused on the current step.
- Stop and ask for clarification if a step is ambiguous.

#### Example TDD Session

```ruby
# Step 1: Write first failing test
RSpec.describe YARD::Parser::SourceParser do
  describe '#parse' do
    it 'returns a parser instance' do
      parser = YARD::Parser::SourceParser.parse_string('class Foo; end')
      expect(parser).to be_a(YARD::Parser::SourceParser)
    end
  end
end

# Run test → RED (method doesn't exist)

# Step 2: Minimal code to pass
module YARD
  module Parser
    class SourceParser
      def self.parse_string(source)
        new
      end
    end
  end
end

# Run test → GREEN

# Step 3: Write next failing test
it 'creates a code object for the class' do
  YARD::Parser::SourceParser.parse_string('class Foo; end')
  expect(YARD::Registry.at('Foo')).to be_a(YARD::CodeObjects::ClassObject)
end

# Run test → RED (object not created)

# Step 4: Implement just enough to pass
def self.parse_string(source)
  parser = new
  YARD::Registry.register(YARD::CodeObjects::ClassObject.new(:root, 'Foo'))
  parser
end

# Run test → GREEN
# Continue iterating...
```

## Testing Requirements

### Test Framework

- Use **RSpec** for all tests
- Tests located in `spec/` directory
- Mirror the structure of `lib/` in `spec/`
- Use `spec_helper.rb` for shared configuration

### Coverage Target

Maintain **high code coverage** (aim for 90%+) through TDD practice.

### Test Organization

```ruby
RSpec.describe ClassName do
  describe '#method_name' do
    context 'when condition is met' do
      it 'does something specific' do
        # test code
      end
    end

    context 'when condition is not met' do
      it 'handles the alternative case' do
        # test code
      end
    end
  end
end
```

### Critical Test Cases

- Parser tests for all Ruby syntax variations
- Handler tests for different statement types
- Cross-Ruby-version compatibility (currently 2.2-3.4)
- Edge cases: unicode, special characters, encodings
- Error conditions and graceful degradation

### Test Helpers

- Use `parse_file` helper from spec_helper for parsing tests
- Use `undoc_error` for testing documentation warnings
- Mock external dependencies appropriately

## Running Tests

```bash
# Run all tests
bundle exec rake

# Run specific test file
bundle exec rspec spec/parser/source_parser_spec.rb

# Run specific test by line number
bundle exec rspec spec/parser/source_parser_spec.rb:42

# Run tests with coverage
COVERAGE=1 bundle exec rake
```

## Ruby Version Compatibility

### Current Support

- Actively tested: Ruby 2.2, 2.3, 2.4, 2.5, 2.6, 2.7, 3.0, 3.1, 3.2, 3.3, 3.4
- CI tests on Linux, macOS, and Windows

### Future Direction (Ruby 2.7.4+ Upgrade)

When upgrading minimum version to 2.7.4:

**Remove these components:**

- `lib/yard/parser/ruby/legacy/` - Entire legacy parser
- `lib/yard/handlers/ruby/legacy/` - Legacy handlers
- `lib/yard/core_ext/hash.rb` - Ruby 1.8.7 backport
- `lib/yard/rubygems/backports/` - RubyGems 1.8 backports
- Ruby 1.8/1.9 version checks throughout codebase

**Update these:**

- `YARD.ruby18?` and `YARD.ruby19?` methods (remove)
- `RUBY18` and `RUBY19` constants (remove)
- CLI `--legacy` flag (remove)
- Conditional code checking for Ruby < 2.0

## Configuration & Settings

### Gemspec Configuration

Located in `yard.gemspec`:

- Dependencies are minimal by design
- Optional dependencies in Gemfile groups
- Add `required_ruby_version` when upgrading minimum version

### YARD Configuration

Users can configure via `.yardopts` and `~/.yard/config`:

- Document with `@!yard.config` tags
- Respect user configuration in templates and formatters

## Error Handling

- Raise specific exception classes (inherit from `YARD::Error`)
- Log warnings for non-fatal issues using `YARD.log`
- Provide helpful error messages with context
- Handle encoding errors gracefully
- Never crash on malformed input - log and continue

## Performance Considerations

### Parser Performance

- Ripper parser is faster than Legacy parser
- Cache parsed results in Registry
- Lazy-load code objects when possible
- Consider memory usage with large codebases

### Registry Optimization

- Use efficient lookup structures
- Implement lazy loading for large registries
- Profile with real-world large projects

## Documentation

- Keep CHANGELOG.md updated with significant changes
- Update docs/ markdown files for architecture changes
- Keep README.md examples current
- Document breaking changes prominently
- Use inline YARD comments for API documentation

## Key Documents

Always consult these before implementing features:

- **README.md** - Project overview and getting started
- **CHANGELOG.md** - Version history and breaking changes
- **docs/GettingStarted.md** - User guide
- **docs/Parser.md** - Parser architecture
- **docs/Handlers.md** - Handler system
- **docs/Tags.md** - Tag reference
- **docs/Templates.md** - Template system

## Code Quality Checklist

Before committing, ensure:

- [ ] **TDD process followed** - Tests written before implementation
- [ ] All tests pass (`bundle exec rake`)
- [ ] Code follows Ruby style conventions
- [ ] YARD documentation for public methods
- [ ] No Ruby warnings when running tests
- [ ] Backward compatibility maintained (unless breaking change)
- [ ] CHANGELOG.md updated for user-facing changes
- [ ] Cross-platform compatibility considered (Windows, macOS, Linux)

## Git Commit Conventions

Follow these conventions for clear history:

- `feat: Add new feature` - New functionality
- `fix: Resolve bug in parser` - Bug fixes
- `docs: Update README` - Documentation only
- `test: Add specs for handler` - Adding/updating tests
- `refactor: Simplify parser logic` - Code restructuring
- `chore: Update dependencies` - Build/tooling changes
- `perf: Optimize registry lookup` - Performance improvements

Use descriptive commit messages that explain the "why" not just the "what".

## Pull Request Guidelines

**Branch Strategy:**

1. Ensure local main is up-to-date: `git fetch origin main`
2. Create a new branch from origin/main: `git checkout -b feature/your-feature origin/main`
3. Make your changes following TDD
4. Ensure all tests pass and code quality checks pass
5. Push the branch and create a PR

**PR Description Should Include:**

- What problem does this solve?
- What approach was taken?
- Any breaking changes?
- Testing performed
- Related issues/PRs

## Special Considerations

### Backward Compatibility

- YARD has a large user base - avoid breaking changes
- Deprecate features before removing them
- Provide migration guides for breaking changes
- Support multiple Ruby versions where possible

### Plugin System

- YARD supports plugins via gems
- Don't break plugin APIs without major version bump
- Document extension points clearly
- Consider plugin compatibility in design decisions

### Template System

- Templates are user-customizable
- Don't break existing template overrides
- Document template changes in CHANGELOG
- Provide migration examples for template updates

## Current Priorities

Based on project analysis:

### Ruby 2.7.4+ Upgrade Path

1. Add `required_ruby_version >= 2.7.4` to gemspec
2. Remove legacy parser and handlers
3. Remove Ruby 1.8/1.9 compatibility code
4. Update CI configuration
5. Simplify version check methods
6. Update documentation

### General Maintenance

- Keep up with new Ruby syntax additions
- Improve test coverage for edge cases
- Performance optimizations for large codebases
- Documentation improvements

## Useful Commands

```bash
# Install dependencies
bundle install

# Run full test suite
bundle exec rake

# Run specific spec file
bundle exec rspec spec/path/to/spec.rb

# Generate YARD documentation for YARD itself
bundle exec yardoc

# Start documentation server
bundle exec yard server --reload

# Run benchmarks
ruby benchmarks/parsing.rb

# Check for code issues
ruby -w lib/yard.rb
```

## Getting Help

- Review docs/ directory for architecture documentation
- Check CHANGELOG.md for recent changes and patterns
- Look at similar existing handlers/parsers for examples
- Read inline YARD documentation in code
- Test changes with real-world Ruby projects
