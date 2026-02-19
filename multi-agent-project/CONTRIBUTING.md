# Contributing Guidelines

## Code of Conduct

Be respectful, inclusive, and professional in all interactions.

## Development Process

### 1. Branch Naming

- Feature branches: `feature/description-of-feature`
- Bug fixes: `bugfix/description-of-bug`
- Hotfixes: `hotfix/description-of-hotfix`

### 2. Commit Messages

Follow conventional commits format:

```
type(scope): subject

body

footer
```

Types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`

Example:
```
feat(backend): add user authentication endpoint

Implement JWT-based authentication for API endpoints.
Add token validation middleware.

Closes #123
```

### 3. Pull Request Process

1. Create feature branch from `develop`
2. Make your changes with clear commits
3. Push to remote: `git push origin feature/your-feature`
4. Create PR with descriptive title and description
5. Link related issues
6. Request reviewers
7. Address review feedback
8. Merge using squash strategy

### 4. Code Review Checklist

- [ ] Code follows project style guidelines
- [ ] Changes are well-documented
- [ ] Tests are included and passing
- [ ] No breaking changes without discussion
- [ ] Commit messages are clear
- [ ] No merge conflicts

### 5. Testing

- Write unit tests for new features
- Ensure all tests pass locally
- Maintain or improve code coverage
- Test edge cases and error scenarios

### 6. Documentation

- Update README.md for major changes
- Add inline comments for complex logic
- Update API documentation
- Include examples where helpful

## Merge Strategy

- **Feature → Develop**: Squash merge (clean history)
- **Develop → Main**: Squash merge (one commit per release)
- **Hotfix → Main**: Regular merge (preserve history)

## Release Checklist

- [ ] All features merged to develop
- [ ] All tests passing
- [ ] Documentation updated
- [ ] Version number updated
- [ ] Release notes prepared
- [ ] Develop merged to main
- [ ] Release tag created
- [ ] Release published

## Questions or Issues?

Contact the project maintainers or create an issue on GitHub.
