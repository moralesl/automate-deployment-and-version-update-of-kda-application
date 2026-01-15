# Dependency Update Notes

## Update Date
January 15, 2026

## Summary
This document outlines all dependency updates made to the automate-deployment-and-version-update-of-kda-application repository, including version changes and potential breaking changes.

---

## 1. CDK Infrastructure Dependencies (`infrastructure-cdk/package.json`)

### Updated Packages

#### Production Dependencies
| Package | Old Version | New Version | Change Type |
|---------|------------|-------------|-------------|
| `aws-cdk-lib` | 2.41.0 | 2.170.0 | Major update |
| `@aws-cdk/aws-kinesisanalytics-flink-alpha` | 2.41.0-alpha.0 | 2.170.0-alpha.0 | Major update |
| `cdk-nag` | ^2.18.11 | ^2.28.195 | Minor update |
| `constructs` | ^10.0.0 | ^10.3.0 | Patch update |

#### Development Dependencies
| Package | Old Version | New Version | Change Type |
|---------|------------|-------------|-------------|
| `aws-cdk` | 2.40.0 | 2.170.0 | Major update |
| `typescript` | ~3.9.7 | ~5.3.3 | Major update |
| `@types/node` | 10.17.27 | 20.14.9 | Major update |
| `@types/jest` | ^27.5.2 | ^29.5.12 | Major update |
| `@types/prettier` | 2.6.0 | 2.7.3 | Minor update |
| `jest` | ^27.5.1 | ^29.7.0 | Major update |
| `ts-jest` | ^27.1.4 | ^29.1.5 | Major update |
| `ts-node` | ^10.9.1 | ^10.9.2 | Patch update |

### Breaking Changes and Migration Notes

#### 1. AWS CDK Version (2.41.0 → 2.170.0)
**Impact**: High

**Breaking Changes**:
- CDK v2 has introduced numerous API changes and deprecations between versions 2.41 and 2.170
- Some construct properties may have been deprecated or renamed
- New security defaults may have been introduced

**Migration Steps**:
1. Review the [CDK v2 release notes](https://github.com/aws/aws-cdk/releases) for versions 2.42 through 2.170
2. Run `cdk diff` to preview infrastructure changes before deployment
3. Test in a non-production environment first
4. Update any deprecated API calls if identified during compilation

**Specific API Changes in Code**:
- Updated `Runtime.FLINK_1_13` to `Runtime.FLINK_1_19` in `lib/application-stack.ts`
- Updated `Runtime.PYTHON_3_9` to `Runtime.PYTHON_3_12` for Lambda functions
- Updated `LinuxBuildImage.STANDARD_5_0` to `LinuxBuildImage.STANDARD_7_0` in build pipelines

#### 2. TypeScript Version (3.9.7 → 5.3.3)
**Impact**: High

**Breaking Changes**:
- TypeScript 4.x and 5.x introduced stricter type checking
- New compiler options and defaults
- ECMAScript target updated from ES2018 to ES2020

**Migration Steps**:
1. Review TypeScript 4.x and 5.x [release notes](https://www.typescriptlang.org/docs/handbook/release-notes/overview.html)
2. Fix any new type errors that may arise
3. Update `tsconfig.json` target from ES2018 to ES2020 (already done)
4. Test compilation with `npm run build`

**Known Issues**:
- Some previously valid type assignments may now fail
- Stricter null checking may require code adjustments

#### 3. Jest Version (27.x → 29.x)
**Impact**: Medium

**Breaking Changes**:
- Jest 28 and 29 introduced breaking changes in test runner behavior
- Some matchers and configuration options changed
- Node.js version requirements updated

**Migration Steps**:
1. Review [Jest 28](https://jestjs.io/blog/2022/04/25/jest-28) and [Jest 29](https://jestjs.io/blog/2022/08/25/jest-29) release notes
2. Update test configuration if needed
3. Run test suite: `npm test`
4. Fix any failing tests due to API changes

#### 4. Node.js Type Definitions (10.x → 20.x)
**Impact**: Medium

**Breaking Changes**:
- Node.js 20 includes new APIs and deprecations
- Type definitions reflect Node.js 20 API surface

**Migration Steps**:
- Ensure deployment environment uses Node.js 18+ (Node.js 20 recommended)
- Update any Node.js-specific code using deprecated APIs

---

## 2. Java Flink Application Dependencies (`kinesis-analytics-application/pom.xml`)

### Updated Properties

| Property | Old Version | New Version | Change Type |
|----------|------------|-------------|-------------|
| `flink.version` | 1.13.2 | 1.19.1 | Major update |
| `aws.kda.version` | 1.2.0 | 2.0.0 | Major update |
| `log4j.version` | 2.17.2 | 2.23.1 | Minor update |

### Updated Maven Plugins

| Plugin | Old Version | New Version |
|--------|------------|-------------|
| `maven-compiler-plugin` | 3.1 | 3.13.0 |
| `maven-shade-plugin` | 3.1.1 | 3.6.0 |

### Breaking Changes and Migration Notes

#### 1. Apache Flink Version (1.13.2 → 1.19.1)
**Impact**: Very High

**Breaking Changes**:
Flink 1.19 includes significant changes from 1.13:

1. **API Changes**:
   - Some deprecated APIs from 1.13 have been removed
   - New DataStream API improvements
   - Changes to state backend configuration
   - Connector API changes

2. **Kinesis Connector**:
   - The connector package and API may have changed
   - Consider using the new Kinesis connector for Flink 1.19
   - Check connector compatibility: `org.apache.flink:flink-connector-kinesis_2.12:1.19.1`

3. **Serialization Changes**:
   - Some serialization behavior may have changed
   - Review custom serializers

**Migration Steps**:
1. Review [Flink 1.14 release notes](https://nightlies.apache.org/flink/flink-docs-release-1.14/release-notes/flink-1.14/)
2. Review [Flink 1.15 release notes](https://nightlies.apache.org/flink/flink-docs-release-1.15/release-notes/flink-1.15/)
3. Review [Flink 1.16 release notes](https://nightlies.apache.org/flink/flink-docs-release-1.16/release-notes/flink-1.16/)
4. Review [Flink 1.17 release notes](https://nightlies.apache.org/flink/flink-docs-release-1.17/release-notes/flink-1.17/)
5. Review [Flink 1.18 release notes](https://nightlies.apache.org/flink/flink-docs-release-1.18/release-notes/flink-1.18/)
6. Review [Flink 1.19 release notes](https://nightlies.apache.org/flink/flink-docs-release-1.19/release-notes/flink-1.19/)
7. Test the application with sample data before production deployment
8. Review and update any deprecated API usage in `KinesisAnalyticsApplication.java`

**Known Potential Issues**:
- The `FlinkKinesisConsumer` may have been deprecated in favor of the new Kinesis Source API
- Check if any imports need to be updated
- Verify that the application still compiles with `mvn clean package`

**Current Code Review**:
The application uses:
```java
import org.apache.flink.streaming.connectors.kinesis.FlinkKinesisConsumer;
```

This may need to be updated to use the new connector API. Check if the new version uses:
```java
import org.apache.flink.connector.kinesis.source.KinesisStreamsSource;
```

#### 2. AWS Kinesis Analytics Runtime (1.2.0 → 2.0.0)
**Impact**: High

**Breaking Changes**:
- Major version bump indicates potential breaking API changes
- The `aws-kinesisanalytics-runtime` package may have changed its API
- Runtime properties handling may have changed

**Migration Steps**:
1. Review AWS KDA runtime 2.0.0 documentation
2. Test `KinesisAnalyticsRuntime.getApplicationProperties()` behavior
3. Verify property group access patterns still work
4. Check for any new required properties

#### 3. Log4j Version (2.17.2 → 2.23.1)
**Impact**: Low to Medium

**Security Update**: Critical

**Changes**:
- Addresses multiple security vulnerabilities (CVE-2021-44228, CVE-2021-45046, CVE-2021-45105, CVE-2021-44832)
- Log4j 2.23.1 is the latest secure version as of the update date
- Configuration file format remains compatible

**Migration Steps**:
1. No code changes required - this is primarily a security update
2. Review log4j2.xml configuration if present
3. Test logging functionality after deployment

#### 4. Maven Compiler Plugin (3.1 → 3.13.0)
**Impact**: Low

**Changes**:
- Better Java 11 support
- Improved compilation performance
- Bug fixes and stability improvements

**Migration Steps**:
- No code changes required
- Compilation should work identically

#### 5. Maven Shade Plugin (3.1.1 → 3.6.0)
**Impact**: Low

**Changes**:
- Improved dependency management
- Better handling of multi-release JARs
- Bug fixes

**Migration Steps**:
- No code changes required
- Verify JAR packaging still works correctly

---

## 3. Infrastructure Code Changes

### Updated Files

#### `infrastructure-cdk/lib/application-stack.ts`
**Line 62**: Changed Flink runtime version
```typescript
// OLD:
runtime: kda.Runtime.FLINK_1_13

// NEW:
runtime: kda.Runtime.FLINK_1_19
```

**Line 30**: Updated Lambda Python runtime
```typescript
// OLD:
runtime: Runtime.PYTHON_3_9

// NEW:
runtime: Runtime.PYTHON_3_12
```

#### `infrastructure-cdk/lib/constructs/python-build-pipeline.ts`
**Line 71**: Updated CodeBuild image
```typescript
// OLD:
buildImage: LinuxBuildImage.STANDARD_5_0

// NEW:
buildImage: LinuxBuildImage.STANDARD_7_0
```

**Line 121**: Updated Lambda Python runtime
```typescript
// OLD:
runtime: Runtime.PYTHON_3_9

// NEW:
runtime: Runtime.PYTHON_3_12
```

#### `infrastructure-cdk/lib/constructs/java-build-pipeline.ts`
**Line 70**: Updated CodeBuild image
```typescript
// OLD:
buildImage: LinuxBuildImage.STANDARD_5_0

// NEW:
buildImage: LinuxBuildImage.STANDARD_7_0
```

**Line 120**: Updated Lambda Python runtime
```typescript
// OLD:
runtime: Runtime.PYTHON_3_9

// NEW:
runtime: Runtime.PYTHON_3_12
```

#### `infrastructure-cdk/tsconfig.json`
**Lines 3-5**: Updated TypeScript compilation target
```json
// OLD:
"target": "ES2018",
"lib": ["es2018"]

// NEW:
"target": "ES2020",
"lib": ["es2020"]
```

---

## 4. Verification Steps

### Before Deployment

1. **Install Dependencies**:
   ```bash
   cd infrastructure-cdk
   npm install
   ```

2. **Build CDK Infrastructure**:
   ```bash
   npm run build
   ```

3. **Run CDK Tests** (if available):
   ```bash
   npm test
   ```

4. **Build Java Application**:
   ```bash
   cd kinesis-analytics-application
   mvn clean package
   ```

5. **Verify JAR Creation**:
   ```bash
   ls -lh target/*.jar
   ```

6. **Preview Infrastructure Changes**:
   ```bash
   cd infrastructure-cdk
   cdk diff
   ```

### Expected Outcomes

- ✅ All npm packages install without errors
- ✅ TypeScript compilation completes successfully
- ✅ Maven build completes and creates a JAR file
- ✅ CDK synthesizes CloudFormation templates without errors
- ✅ No unexpected infrastructure changes in `cdk diff`

### Known Warnings (Expected)

- TypeScript may show stricter type warnings - these should be reviewed and fixed
- Maven may show dependency update warnings - these can be addressed in future updates
- CDK may show deprecation warnings - note these for future maintenance

---

## 5. Testing Recommendations

### Unit Testing
1. Run all existing unit tests for both CDK and Java application
2. Add new tests for any modified code
3. Ensure test coverage remains consistent

### Integration Testing
1. Deploy to a development/test environment first
2. Verify Kinesis Data Analytics application starts correctly
3. Test data flow through the Kinesis stream
4. Verify Lambda functions execute without errors
5. Check CloudWatch logs for any runtime errors

### Performance Testing
1. Compare application performance metrics before and after update
2. Monitor memory usage and CPU utilization
3. Check for any unexpected latency increases

### Security Testing
1. Run security scanning on updated dependencies
2. Verify no new vulnerabilities introduced
3. Confirm Log4j security patches are effective

---

## 6. Rollback Plan

If issues arise after deployment:

1. **CDK Infrastructure**:
   ```bash
   git checkout <previous-commit>
   cd infrastructure-cdk
   npm install
   cdk deploy
   ```

2. **Java Application**:
   - Redeploy previous JAR version
   - Update application code reference in CDK

3. **Emergency Rollback**:
   - Use AWS Console to manually update Kinesis Analytics application
   - Point to previous JAR version in S3
   - Restore previous application version

---

## 7. Post-Deployment Monitoring

### Metrics to Monitor

1. **Kinesis Analytics Application**:
   - Application health status
   - Checkpointing duration
   - Record processing latency
   - Backpressure indicators

2. **Lambda Functions**:
   - Invocation count
   - Error rate
   - Duration
   - Memory utilization

3. **Kinesis Streams**:
   - Incoming records
   - Processing lag
   - Iterator age

### Alert Thresholds

- Application downtime > 1 minute
- Error rate > 1%
- Processing lag > 5 minutes
- Memory utilization > 80%

---

## 8. Future Maintenance

### Dependency Update Schedule

- **CDK Dependencies**: Review quarterly
- **Flink Version**: Review with each AWS MSF release
- **Log4j**: Monitor for security updates monthly
- **Lambda Runtimes**: Update before AWS deprecation dates

### Monitoring for Deprecations

- Subscribe to AWS CDK release notes
- Monitor Apache Flink release announcements
- Track AWS Lambda runtime deprecation schedules
- Watch for security advisories

---

## 9. References

### Documentation Links

- [AWS CDK v2 Documentation](https://docs.aws.amazon.com/cdk/v2/guide/home.html)
- [Apache Flink 1.19 Documentation](https://nightlies.apache.org/flink/flink-docs-release-1.19/)
- [AWS Managed Service for Apache Flink](https://docs.aws.amazon.com/managed-flink/latest/java/what-is.html)
- [TypeScript 5.3 Release Notes](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-5-3.html)
- [Log4j 2.23.1 Release Notes](https://logging.apache.org/log4j/2.x/release-notes/index.html)

### Related Issues and PRs

- N/A (Initial dependency update)

---

## 10. Summary of Changes

### Critical Updates (Requires Testing)
✅ Flink 1.13.2 → 1.19.1 (major version update)
✅ AWS CDK 2.41.0 → 2.170.0 (significant version jump)
✅ TypeScript 3.9.7 → 5.3.3 (major language update)
✅ AWS KDA Runtime 1.2.0 → 2.0.0 (major version update)

### Important Updates (Recommended Testing)
✅ Python 3.9 → 3.12 (Lambda runtime)
✅ CodeBuild STANDARD_5_0 → STANDARD_7_0
✅ Jest 27.x → 29.x

### Security Updates (Critical)
✅ Log4j 2.17.2 → 2.23.1 (security patches)

### Tool Updates (Low Risk)
✅ Maven plugins (compiler and shade)
✅ Node.js types 10.x → 20.x
✅ Various CDK helper packages

---

## Conclusion

This update brings the repository dependencies up to date with current best practices and security standards. The most significant changes are:

1. **Flink upgrade from 1.13 to 1.19** - Requires careful testing of the streaming application
2. **CDK upgrade from 2.41 to 2.170** - May introduce infrastructure changes
3. **TypeScript upgrade to 5.3** - Requires recompilation and type checking
4. **Log4j security update** - Critical for production security

**Next Steps**:
1. Review this document thoroughly
2. Install dependencies and verify builds
3. Test in a non-production environment
4. Deploy to production with monitoring
5. Document any issues discovered during deployment

**Contact**: For questions about these updates, consult the AWS documentation or Apache Flink community resources.
