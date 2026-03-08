# Non-Blocking Pre-Commit Quality Feedback Pattern

**Design Concept**  
**Last Updated:** January 2026  
**Status:** Proposed Enhancement to Enterprise AI Framework  
**Context:** Integration with SPARK framework quality gates

---

## Problem Statement

AI coding agents (GitHub Copilot, Factory.ai) commit code progressively as they work. Current quality feedback happens only at the PR level via GitHub Actions workflows, which means:

- Agents don't see quality issues until after pushing commits
- Feedback cycle is delayed by minutes (CI/CD execution time)
- Agents might build on faulty foundations before getting feedback
- No early awareness of quality degradation during development

However, **blocking commits on quality failures would disrupt the agent's natural workflow**, as:

- Agents build features incrementally (early commits may be legitimately incomplete)
- Full quality analysis takes 2-5+ minutes (too slow for every commit)
- Agents need flexibility to commit work-in-progress
- The PR quality gate is the definitive checkpoint, not individual commits

---

## Design Concept: Informational Pre-Commit Hook

**Core Principle:** Provide quality feedback at commit time **without blocking the commit**.

The pre-commit hook runs quality analysis and displays results, but always exits successfully (exit code 0). This gives agents early awareness while preserving workflow flexibility.

### Design Metaphor: The Ember Pattern

In relation to the SPARK framework, this pattern is sometimes called the "ember pattern":

- **SPARK** = Self-propagating instruction framework (the fire that spreads knowledge)
- **Embers** = Non-blocking feedback signals (the glow that provides awareness)

Like embers from a fire, these pre-commit signals:
- Provide visible indication without blocking progress
- May catch attention and prompt action
- Don't force a response but make status clear
- Naturally complement the main framework (SPARK)

The metaphor captures the relationship: SPARK propagates standards and procedures, while embers provide gentle, non-blocking feedback signals that agents may respond to proactively.

### Conceptual Flow

```
Agent commits code
    ↓
Pre-commit hook executes
    ↓
Quality analysis runs
    ↓
Results displayed in command output
    ↓
Commit proceeds regardless of results
    ↓
Agent sees feedback in command history
    ↓
Agent may proactively address issues OR continue working
```

---

## Implementation Patterns

### Pattern 1: Full Quality Analysis (Comprehensive Feedback)

```bash
#!/bin/bash
# .git/hooks/pre-commit

echo "🔍 Running quality analysis (informational only)..."
echo "===================================================="

# Run complete quality analysis
pwsh ./.devtools/scripts/quality-analysis-complete.ps1 > /tmp/quality-output.txt 2>&1
exit_code=$?

# Display results
if [ $exit_code -eq 0 ]; then
    echo "✅ Quality gate: PASSED"
    echo "   - SonarQube: PASSED"
    echo "   - Coverage: ≥80%"
    echo "   - Security: No Critical/High issues"
else
    echo "⚠️  Quality gate: FAILED (commit proceeding)"
    echo ""
    echo "Issues detected:"
    cat /tmp/quality-output.txt
    echo ""
    echo "💡 These issues should be addressed before PR completion"
    echo "   Run: pwsh ./.devtools/scripts/quality-analysis-complete.ps1"
fi

echo "===================================================="
echo "Commit proceeding..."

# Always exit 0 - never block
exit 0
```

**Characteristics:**
- **Runtime:** 2-5 minutes (full SonarQube + tests + security)
- **Feedback:** Comprehensive quality status
- **Trade-off:** Slower commits, but complete picture
- **Best for:** Final commits before PR, or when agent has time

### Pattern 2: Fast Health Check (Quick Feedback)

```bash
#!/bin/bash
# .git/hooks/pre-commit

echo "🔍 Quick quality health check (informational only)..."
echo "======================================================"

# Fast checks only (~10 seconds)
echo "Linting..."
lint_result=$(npm run lint 2>&1)
echo "$lint_result" | head -20

echo ""
echo "Type checking..."
type_result=$(npm run type-check 2>&1)
echo "$type_result" | head -20

echo ""
echo "Test coverage (from last run)..."
coverage_result=$(npm run test:coverage --silent 2>&1 | grep "Coverage" || echo "No recent coverage data")
echo "$coverage_result"

echo ""
echo "💡 Full quality analysis will run on PR"
echo "   To run locally: pwsh ./.devtools/scripts/quality-analysis-complete.ps1"
echo "======================================================"

# Never block
exit 0
```

**Characteristics:**
- **Runtime:** 5-15 seconds (linting + type checking only)
- **Feedback:** Surface-level issues (syntax, types, basic style)
- **Trade-off:** Faster, but less comprehensive
- **Best for:** Every commit during active development

### Pattern 3: Adaptive (Conditional Depth)

```bash
#!/bin/bash
# .git/hooks/pre-commit

# Check commit message for quality keywords
commit_msg=$(git log -1 --pretty=%B 2>/dev/null || cat .git/COMMIT_EDITMSG)

if echo "$commit_msg" | grep -qiE "(final|complete|ready|finish)"; then
    echo "🔍 Detected completion keyword - running full quality analysis..."
    pwsh ./.devtools/scripts/quality-analysis-complete.ps1 || true
else
    echo "🔍 Running quick health check..."
    npm run lint 2>&1 | head -10
    npm run type-check 2>&1 | head -10
fi

echo ""
echo "💡 Commit proceeding regardless of results"

# Never block
exit 0
```

**Characteristics:**
- **Runtime:** Adaptive (5 seconds to 5 minutes based on commit message)
- **Feedback:** Matches development phase
- **Best for:** Sophisticated workflows where agent signals intent

---

## Agent Behavior Scenarios

### Scenario 1: Agent Sees Issues and Self-Corrects

```
Agent: Implements authentication feature
Agent: git commit -m "Add user authentication"
    ↓
Pre-commit hook output:
⚠️  Quality gate: FAILED (commit proceeding)
Issues detected:
- Test coverage: 65% (need ≥80%)
- Missing tests for: auth.service.ts, auth.controller.ts
- Code smell: Complex method in auth.service.ts line 45
==================================================
Commit proceeding...
[main abc123] Add user authentication
    ↓
Agent sees output in context
Agent: "I notice coverage is below threshold. Adding tests..."
Agent: Creates test files
Agent: git commit -m "Add authentication tests"
    ↓
Pre-commit hook output:
✅ Quality gate: PASSED
   - Coverage: 87%
==================================================
```

**Outcome:** Agent proactively addressed issues based on feedback

### Scenario 2: Agent Continues, PR Gate Catches Issues

```
Agent: Implements feature incrementally
Agent: git commit -m "WIP: Add authentication (part 1)"
    ↓
Pre-commit hook output:
⚠️  Quality gate: FAILED (commit proceeding)
Issues detected:
- Test coverage: 45% (incomplete feature)
==================================================
    ↓
Agent: Continues working (ignores WIP feedback)
Agent: git commit -m "WIP: Add authentication (part 2)"
    ↓
Agent: Opens PR when complete
    ↓
PR quality gate workflow runs (enforcing)
    ↓
Quality gate: FAILED
    ↓
Agent: Sees PR check failure (authoritative feedback)
Agent: Adds tests to meet requirements
Agent: Commits fixes
    ↓
Quality gate: PASSED ✅
```

**Outcome:** Agent worked progressively, addressed issues at PR level (acceptable pattern)

### Scenario 3: Agent Ignores Feedback Entirely

```
Agent: Works through entire feature
Agent: Multiple commits with quality feedback shown
Agent: Opens PR
    ↓
PR quality gate: FAILED (enforcing)
    ↓
Agent must address issues (cannot merge without passing)
```

**Outcome:** PR gate enforcement ensures quality regardless of pre-commit behavior

---

## Gradient of Feedback

This pattern creates a **feedback gradient** rather than binary gates:

| Checkpoint | Timing | Nature | Enforcement |
|------------|--------|--------|-------------|
| **Pre-commit hook** | Every commit | Informational | Non-blocking |
| **PR quality gate** | PR creation/update | Authoritative | Blocking |
| **Branch protection** | Merge attempt | Final validation | Blocking |

**Philosophy:** Early feedback is informational; final checkpoints are enforcing.

---

## Integration with SPARK Framework

### AGENTS.md Documentation Pattern

```markdown
## Quality Feedback During Development

### Pre-Commit Quality Analysis (Informational)
When you commit code, quality analysis runs automatically:

- ✅ **Quality passes:** You see confirmation and detailed metrics
- ⚠️  **Quality fails:** You see specific issues but commit proceeds
- 💡 **Proactive fixing:** Consider addressing issues early for faster PR completion

**Important:** Pre-commit feedback is informational only. Commits are never blocked.

### PR Quality Gate (Enforcing)
Before work can be merged, the PR quality gate must pass:

- **SonarQube quality gate:** MUST be PASSED
- **Test coverage:** MUST be ≥80%
- **Security vulnerabilities:** MUST have 0 Critical/High issues
- **All automated tests:** MUST pass

**This is the authoritative quality checkpoint.** Work is not complete until this passes.

### Professional Development Pattern
1. Commit implementation work (pre-commit shows quality status)
2. Review pre-commit feedback for early issues
3. Address issues proactively if reasonable
4. Continue building feature
5. Open PR when feature complete
6. Ensure PR quality gate passes before requesting review
7. Iterate based on PR feedback until gate passes
```

### Skills Integration

```markdown
# .github/skills/quality-gate-workflow/SKILL.md
---
name: quality-gate-workflow
description: Enterprise quality analysis and validation process
---

## Pre-Commit Quality Feedback

You may see quality analysis results after committing. This is informational:

- If quality passes: ✅ Continue with confidence
- If quality fails: ⚠️  Note issues, but continue working if mid-implementation
- Address issues before PR completion

## PR Quality Gate (Final Validation)

Before completing work:

1. Run final verification:
   `pwsh ./.devtools/scripts/quality-analysis-complete.ps1`

2. Quality gate must show PASSED:
   - SonarQube: PASSED
   - Coverage: ≥80%
   - Security: 0 Critical/High issues

3. If quality gate fails:
   - Review server analysis results
   - Fix identified issues
   - Re-run verification
   - Repeat until PASSED

CRITICAL: Quality gate MUST pass before work is considered complete.
```

---

## Installation and Configuration

### Enterprise Installer Integration

```powershell
# enterprise-true-installer.ps1

Write-Host "Configuring pre-commit quality feedback..."
$hookMode = Read-Host @"
Select pre-commit quality feedback mode:
  [1] None (rely on PR quality gates only)
  [2] Fast health check (~10 seconds, every commit) [RECOMMENDED]
  [3] Full quality analysis (~2-5 minutes, every commit)
  [4] Adaptive (fast normally, full on 'final' commits)

Choice (1-4)
"@

switch ($hookMode) {
    "1" {
        Write-Host "✓ No pre-commit hook configured" -ForegroundColor Yellow
    }
    "2" {
        Copy-Item "$PSScriptRoot/hooks/pre-commit-fast.sh" ".git/hooks/pre-commit"
        if ($IsLinux -or $IsMacOS) { chmod +x .git/hooks/pre-commit }
        Write-Host "✓ Fast health check pre-commit hook installed" -ForegroundColor Green
    }
    "3" {
        Copy-Item "$PSScriptRoot/hooks/pre-commit-full.sh" ".git/hooks/pre-commit"
        if ($IsLinux -or $IsMacOS) { chmod +x .git/hooks/pre-commit }
        Write-Host "✓ Full quality analysis pre-commit hook installed" -ForegroundColor Green
        Write-Host "  Note: This will add 2-5 minutes to each commit" -ForegroundColor Yellow
    }
    "4" {
        Copy-Item "$PSScriptRoot/hooks/pre-commit-adaptive.sh" ".git/hooks/pre-commit"
        if ($IsLinux -or $IsMacOS) { chmod +x .git/hooks/pre-commit }
        Write-Host "✓ Adaptive pre-commit hook installed" -ForegroundColor Green
    }
}
```

---

## Benefits of Non-Blocking Pattern

### For AI Agents

1. **Early awareness** of quality issues without workflow disruption
2. **Proactive correction opportunity** before PR review
3. **Learning signal** from repeated feedback patterns
4. **Flexibility** to work incrementally on complex features
5. **Natural workflow** preserved (commit freely during development)

### For Development Teams

1. **Faster iteration** when agents self-correct early
2. **Cleaner PRs** when issues are addressed proactively
3. **Reduced CI/CD load** if agents fix issues before pushing
4. **No false positives blocking work** (WIP commits are fine)
5. **Definitive quality gate** remains at PR level (unchanged)

### For Enterprise Governance

1. **Quality visibility** at every commit point
2. **Audit trail** of quality feedback shown to agents
3. **Flexibility** to adjust feedback depth based on workflow
4. **No weakening** of PR quality gate enforcement
5. **Shift-left feedback** without shift-left enforcement

---

## Trade-offs and Considerations

### Performance Impact

**Full quality analysis every commit:**
- ❌ Adds 2-5 minutes per commit
- ❌ May cause agent session timeouts
- ❌ Redundant when committing frequently
- ✅ Provides complete picture at each checkpoint

**Fast health check every commit:**
- ✅ Adds only 5-15 seconds per commit
- ✅ Minimal workflow disruption
- ❌ May miss issues caught by full analysis
- ✅ Acceptable trade-off for in-progress work

**Recommendation:** Fast health check for most use cases, with option to run full analysis on-demand.

### Agent Behavior Uncertainty

**Unknown:** Whether agents will consistently react to informational (non-blocking) feedback.

**Mitigation:**
1. PR quality gate remains the definitive checkpoint
2. Pre-commit feedback is "nice to have" early awareness
3. No dependency on agent reacting to informational output
4. Value is in **opportunity** for early correction, not guarantee

### Workflow Compatibility

**Works well with:**
- Progressive feature development (multiple commits)
- Iterative refinement workflows
- Agent-assisted development with human oversight
- Experimentation and prototyping

**May conflict with:**
- Strict commit discipline requirements (every commit must be perfect)
- Workflows expecting commit hooks to enforce standards
- Traditional development practices expecting blocking gates

---

## Success Metrics

### Quantitative

1. **Agent self-correction rate:** % of times agent addresses pre-commit issues before PR
2. **PR quality gate first-pass rate:** % of PRs passing quality gate on first run
3. **Average commits per PR:** Lower may indicate better early quality awareness
4. **Time to quality gate pass:** Faster if agents address issues proactively
5. **CI/CD compute costs:** Lower if agents fix issues before pushing

### Qualitative

1. **Agent appears to learn** from repeated feedback patterns
2. **PRs arrive cleaner** with fewer quality issues
3. **Less back-and-forth** on quality issues in PR reviews
4. **Teams report faster delivery** due to earlier issue detection

---

## Future Enhancements

### Adaptive Feedback Depth

Hook could analyze commit patterns to determine optimal feedback level:
- First few commits: Fast health check only
- Middle commits: Fast health check
- Final commit (detected by keywords): Full analysis
- After quality failure: More detailed analysis next time

### Agent-Specific Feedback

If agent identity is detectable, feedback could be customized:
- New agents: More verbose feedback
- Experienced agents: Concise summaries
- Agents with good track record: Minimal feedback

### Feedback Learning Loop

Aggregate pre-commit feedback and PR outcomes to refine:
- Which feedback leads to agent self-correction
- Optimal feedback verbosity and format
- Most valuable checks to include

---

## Relationship to Other Design Patterns

### SPARK Self-Propagation

Pre-commit hook can verify SPARK breadcrumbs are propagating:

```bash
# Check for SPARK compliance in new/modified READMEs
if git diff --cached --name-only | grep -q "README.md"; then
    if ! grep -q "Instructions: See \[AGENTS.md\]" README.md; then
        echo "⚠️  README missing SPARK breadcrumb"
        echo "   Add: > 🧭 Instructions: See [AGENTS.md](./AGENTS.md)"
    fi
fi
```

### Quality Gate Workflow

Pre-commit hook complements but does not replace PR quality gate:
- **Pre-commit:** Early informational feedback (shift-left awareness)
- **PR gate:** Definitive enforcement (shift-left quality)

### Setup Automation

Enterprise installer can configure pre-commit hooks alongside:
- Quality analysis scripts
- GitHub workflows
- MCP servers
- SPARK templates

---

## Conclusion

The non-blocking pre-commit quality feedback pattern provides **early awareness without enforcing constraints** during development. This aligns with the framework philosophy:

> "We don't expect human developers to magically write enterprise-ready code without tools and feedback. Why do we expect AI agents to do so?"

By providing quality feedback at commit time but preserving workflow flexibility, we give agents the same shift-left tooling humans benefit from—information to improve their work—without assuming perfection at every checkpoint.

The PR quality gate remains the definitive validation point. Pre-commit feedback is an **opportunity** for early correction, not a requirement. This gradient approach matches how humans develop: iterate freely, validate thoroughly before sharing.

---

## References

- **SPARK Framework:** Self-propagating instruction methodology
- **Quality Gate Workflow:** `.devtools/scripts/quality-analysis-complete.ps1`
- **Enterprise Installer:** `enterprise-true-installer.ps1`
- **Empowerment Philosophy:** Framework vision documents
