# 🔐 Arquitectura de Seguridad Crítica

## 🎯 Objetivo

Implementar arquitectura de seguridad de confianza cero (Zero Trust) con encriptación end-to-end, control de acceso granular y auditoría completa para sistemas críticos.

---

## 🔍 ¿Qué es la Arquitectura de Seguridad Crítica?

### **Definición**

La Arquitectura de Seguridad Crítica es un enfoque integral que protege sistemas de amenazas internas y externas mediante múltiples capas de seguridad, autenticación robusta y monitoreo continuo.

### **Objetivos de Seguridad Críticos**

| Capa | Objetivo Básico | Objetivo Avanzado | Objetivo Crítico |
|------|-----------------|-------------------|------------------|
| **Autenticación** | Usuario/Contraseña | 2FA + Biometría | Multi-Factor + Hardware |
| **Autorización** | Roles básicos | RBAC granular | ABAC + Contextual |
| **Encriptación** | TLS 1.2 | TLS 1.3 + mTLS | Quantum-Resistant |
| **Auditoría** | Logs básicos | Logs estructurados | Trazabilidad completa |

---

## 🏗️ Estrategias de Seguridad

### **1. Zero Trust Architecture**

```typescript
// Zero Trust Security Manager
class ZeroTrustSecurityManager {
  private trustEngine: TrustEngine;
  private policyEngine: PolicyEngine;
  private riskAssessor: RiskAssessor;
  private threatIntelligence: ThreatIntelligence;

  constructor() {
    this.trustEngine = new TrustEngine();
    this.policyEngine = new PolicyEngine();
    this.riskAssessor = new RiskAssessor();
    this.threatIntelligence = new ThreatIntelligence();
  }

  async evaluateAccess(request: AccessRequest): Promise<AccessDecision> {
    const startTime = Date.now();
    
    try {
      // Step 1: Identity Verification
      const identityVerification = await this.verifyIdentity(request);
      if (!identityVerification.verified) {
        return this.createDeniedDecision('Identity verification failed', startTime);
      }

      // Step 2: Device Trust Assessment
      const deviceTrust = await this.assessDeviceTrust(request);
      if (!deviceTrust.trusted) {
        return this.createDeniedDecision('Device not trusted', startTime);
      }

      // Step 3: Risk Assessment
      const riskAssessment = await this.assessRisk(request);
      if (riskAssessment.riskLevel === 'critical') {
        return this.createDeniedDecision('Risk level too high', startTime);
      }

      // Step 4: Policy Evaluation
      const policyDecision = await this.evaluatePolicy(request, riskAssessment);
      if (!policyDecision.allowed) {
        return this.createDeniedDecision('Policy violation', startTime);
      }

      // Step 5: Threat Intelligence Check
      const threatCheck = await this.checkThreatIntelligence(request);
      if (threatCheck.threatDetected) {
        return this.createDeniedDecision('Threat detected', startTime);
      }

      // Step 6: Final Trust Calculation
      const trustScore = await this.calculateTrustScore(
        identityVerification,
        deviceTrust,
        riskAssessment,
        policyDecision,
        threatCheck
      );

      if (trustScore < this.getMinimumTrustScore(request.resource)) {
        return this.createDeniedDecision('Insufficient trust score', startTime);
      }

      // Access granted
      const decision = this.createAllowedDecision(trustScore, startTime);
      
      // Log access decision
      await this.logAccessDecision(request, decision);
      
      return decision;

    } catch (error) {
      console.error('Error in access evaluation:', error);
      return this.createDeniedDecision('System error', startTime);
    }
  }

  private async verifyIdentity(request: AccessRequest): Promise<IdentityVerification> {
    const verificationMethods = [
      this.verifyCredentials(request.credentials),
      this.verifyMultiFactor(request.mfaTokens),
      this.verifyBiometrics(request.biometricData),
      this.verifyHardwareToken(request.hardwareToken)
    ];

    const results = await Promise.allSettled(verificationMethods);
    const successfulVerifications = results.filter(r => r.status === 'fulfilled' && r.value.verified);

    return {
      verified: successfulVerifications.length >= 2, // Require at least 2 methods
      methods: successfulVerifications.map(r => (r as PromiseFulfilledResult<any>).value.method),
      confidence: this.calculateVerificationConfidence(successfulVerifications),
      timestamp: new Date()
    };
  }

  private async assessDeviceTrust(request: AccessRequest): Promise<DeviceTrustAssessment> {
    const deviceChecks = [
      this.checkDeviceCompliance(request.deviceId),
      this.checkDeviceHealth(request.deviceId),
      this.checkDeviceLocation(request.deviceId, request.location),
      this.checkDeviceBehavior(request.deviceId)
    ];

    const results = await Promise.allSettled(deviceChecks);
    const passedChecks = results.filter(r => r.status === 'fulfilled' && r.value.passed);

    return {
      trusted: passedChecks.length >= 3, // Require at least 3 checks to pass
      checks: passedChecks.map(r => (r as PromiseFulfilledResult<any>).value),
      trustScore: this.calculateDeviceTrustScore(passedChecks),
      timestamp: new Date()
    };
  }

  private async assessRisk(request: AccessRequest): Promise<RiskAssessment> {
    const riskFactors = [
      this.assessTimeRisk(request.timestamp),
      this.assessLocationRisk(request.location),
      this.assessBehaviorRisk(request.userId),
      this.assessResourceRisk(request.resource),
      this.assessNetworkRisk(request.networkInfo)
    ];

    const results = await Promise.allSettled(riskFactors);
    const riskScores = results
      .filter(r => r.status === 'fulfilled')
      .map(r => (r as PromiseFulfilledResult<any>).value.riskScore);

    const totalRiskScore = riskScores.reduce((sum, score) => sum + score, 0);
    const averageRiskScore = totalRiskScore / riskScores.length;

    return {
      riskLevel: this.categorizeRiskLevel(averageRiskScore),
      riskScore: averageRiskScore,
      factors: results.map(r => r.status === 'fulfilled' ? r.value : null),
      timestamp: new Date()
    };
  }

  private async evaluatePolicy(request: AccessRequest, riskAssessment: RiskAssessment): Promise<PolicyDecision> {
    const policies = await this.policyEngine.getApplicablePolicies(request.resource);
    
    for (const policy of policies) {
      const evaluation = await this.policyEngine.evaluatePolicy(policy, request, riskAssessment);
      
      if (!evaluation.allowed) {
        return {
          allowed: false,
          reason: evaluation.reason,
          policy: policy.id,
          timestamp: new Date()
        };
      }
    }

    return {
      allowed: true,
      reason: 'All policies satisfied',
      policies: policies.map(p => p.id),
      timestamp: new Date()
    };
  }

  private async checkThreatIntelligence(request: AccessRequest): Promise<ThreatIntelligenceCheck> {
    const threats = await this.threatIntelligence.checkThreats({
      userId: request.userId,
      deviceId: request.deviceId,
      location: request.location,
      networkInfo: request.networkInfo,
      timestamp: request.timestamp
    });

    return {
      threatDetected: threats.length > 0,
      threats,
      riskLevel: this.calculateThreatRiskLevel(threats),
      timestamp: new Date()
    };
  }

  private async calculateTrustScore(
    identityVerification: IdentityVerification,
    deviceTrust: DeviceTrustAssessment,
    riskAssessment: RiskAssessment,
    policyDecision: PolicyDecision,
    threatCheck: ThreatIntelligenceCheck
  ): Promise<number> {
    let trustScore = 100;

    // Identity verification impact
    trustScore *= identityVerification.confidence;

    // Device trust impact
    trustScore *= (deviceTrust.trustScore / 100);

    // Risk assessment impact
    const riskMultiplier = this.getRiskMultiplier(riskAssessment.riskLevel);
    trustScore *= riskMultiplier;

    // Threat intelligence impact
    if (threatCheck.threatDetected) {
      trustScore *= 0.5; // Reduce trust by 50% if threats detected
    }

    return Math.max(0, Math.min(100, trustScore));
  }

  private getRiskMultiplier(riskLevel: string): number {
    switch (riskLevel) {
      case 'low': return 1.0;
      case 'medium': return 0.8;
      case 'high': return 0.6;
      case 'critical': return 0.3;
      default: return 0.5;
    }
  }

  private getMinimumTrustScore(resource: string): number {
    // Critical resources require higher trust scores
    if (resource.includes('admin') || resource.includes('financial')) {
      return 80;
    } else if (resource.includes('sensitive')) {
      return 70;
    } else {
      return 60;
    }
  }

  private createAllowedDecision(trustScore: number, startTime: number): AccessDecision {
    return {
      allowed: true,
      reason: 'Access granted',
      trustScore,
      processingTime: Date.now() - startTime,
      timestamp: new Date(),
      sessionToken: this.generateSessionToken(),
      permissions: this.getGrantedPermissions(trustScore)
    };
  }

  private createDeniedDecision(reason: string, startTime: number): AccessDecision {
    return {
      allowed: false,
      reason,
      trustScore: 0,
      processingTime: Date.now() - startTime,
      timestamp: new Date(),
      sessionToken: null,
      permissions: []
    };
  }

  private async logAccessDecision(request: AccessRequest, decision: AccessDecision): Promise<void> {
    const logEntry = {
      timestamp: new Date(),
      request,
      decision,
      metadata: {
        ipAddress: request.ipAddress,
        userAgent: request.userAgent,
        correlationId: request.correlationId
      }
    };

    await this.logAccessEvent(logEntry);
  }

  private generateSessionToken(): string {
    return crypto.randomUUID();
  }

  private getGrantedPermissions(trustScore: number): string[] {
    if (trustScore >= 90) {
      return ['read', 'write', 'delete', 'admin'];
    } else if (trustScore >= 80) {
      return ['read', 'write'];
    } else if (trustScore >= 70) {
      return ['read'];
    } else {
      return [];
    }
  }

  // Placeholder methods for implementation
  private async verifyCredentials(credentials: any): Promise<any> {
    return { verified: true, method: 'credentials' };
  }

  private async verifyMultiFactor(tokens: any): Promise<any> {
    return { verified: true, method: 'mfa' };
  }

  private async verifyBiometrics(data: any): Promise<any> {
    return { verified: true, method: 'biometrics' };
  }

  private async verifyHardwareToken(token: any): Promise<any> {
    return { verified: true, method: 'hardware' };
  }

  private async checkDeviceCompliance(deviceId: string): Promise<any> {
    return { passed: true, check: 'compliance' };
  }

  private async checkDeviceHealth(deviceId: string): Promise<any> {
    return { passed: true, check: 'health' };
  }

  private async checkDeviceLocation(deviceId: string, location: any): Promise<any> {
    return { passed: true, check: 'location' };
  }

  private async checkDeviceBehavior(deviceId: string): Promise<any> {
    return { passed: true, check: 'behavior' };
  }

  private async assessTimeRisk(timestamp: Date): Promise<any> {
    return { riskScore: 20 };
  }

  private async assessLocationRisk(location: any): Promise<any> {
    return { riskScore: 30 };
  }

  private async assessBehaviorRisk(userId: string): Promise<any> {
    return { riskScore: 25 };
  }

  private async assessResourceRisk(resource: string): Promise<any> {
    return { riskScore: 40 };
  }

  private async assessNetworkRisk(networkInfo: any): Promise<any> {
    return { riskScore: 35 };
  }

  private categorizeRiskLevel(score: number): string {
    if (score < 30) return 'low';
    if (score < 60) return 'medium';
    if (score < 80) return 'high';
    return 'critical';
  }

  private calculateVerificationConfidence(verifications: any[]): number {
    return verifications.length * 25; // 25% per verification method
  }

  private calculateDeviceTrustScore(checks: any[]): number {
    return checks.length * 25; // 25% per passed check
  }

  private calculateThreatRiskLevel(threats: any[]): string {
    if (threats.length === 0) return 'low';
    if (threats.length < 3) return 'medium';
    if (threats.length < 5) return 'high';
    return 'critical';
  }

  private async logAccessEvent(logEntry: any): Promise<void> {
    console.log('Access event logged:', logEntry);
  }
}

interface AccessRequest {
  userId: string;
  deviceId: string;
  resource: string;
  credentials: any;
  mfaTokens: any[];
  biometricData: any;
  hardwareToken: any;
  location: any;
  networkInfo: any;
  timestamp: Date;
  ipAddress: string;
  userAgent: string;
  correlationId: string;
}

interface AccessDecision {
  allowed: boolean;
  reason: string;
  trustScore: number;
  processingTime: number;
  timestamp: Date;
  sessionToken: string | null;
  permissions: string[];
}

interface IdentityVerification {
  verified: boolean;
  methods: string[];
  confidence: number;
  timestamp: Date;
}

interface DeviceTrustAssessment {
  trusted: boolean;
  checks: any[];
  trustScore: number;
  timestamp: Date;
}

interface RiskAssessment {
  riskLevel: string;
  riskScore: number;
  factors: any[];
  timestamp: Date;
}

interface PolicyDecision {
  allowed: boolean;
  reason: string;
  policy?: string;
  policies?: string[];
  timestamp: Date;
}

interface ThreatIntelligenceCheck {
  threatDetected: boolean;
  threats: any[];
  riskLevel: string;
  timestamp: Date;
}
```

### **2. API Security Avanzada**

```typescript
// Advanced API Security Manager
class AdvancedAPISecurityManager {
  private rateLimiter: RateLimiter;
  private inputValidator: InputValidator;
  private sqlInjectionProtector: SQLInjectionProtector;
  private xssProtector: XSSProtector;
  private apiKeyManager: APIKeyManager;

  constructor() {
    this.rateLimiter = new RateLimiter();
    this.inputValidator = new InputValidator();
    this.sqlInjectionProtector = new SQLInjectionProtector();
    this.xssProtector = new XSSProtector();
    this.apiKeyManager = new APIKeyManager();
  }

  async secureAPIRequest(request: APIRequest): Promise<SecurityValidationResult> {
    const startTime = Date.now();
    
    try {
      // Step 1: API Key Validation
      const keyValidation = await this.validateAPIKey(request.apiKey);
      if (!keyValidation.valid) {
        return this.createSecurityFailure('Invalid API key', startTime);
      }

      // Step 2: Rate Limiting
      const rateLimitCheck = await this.checkRateLimit(request);
      if (!rateLimitCheck.allowed) {
        return this.createSecurityFailure('Rate limit exceeded', startTime);
      }

      // Step 3: Input Validation
      const inputValidation = await this.validateInput(request.payload);
      if (!inputValidation.valid) {
        return this.createSecurityFailure('Input validation failed', startTime);
      }

      // Step 4: SQL Injection Protection
      const sqlInjectionCheck = await this.checkSQLInjection(request.payload);
      if (sqlInjectionCheck.detected) {
        return this.createSecurityFailure('SQL injection detected', startTime);
      }

      // Step 5: XSS Protection
      const xssCheck = await this.checkXSS(request.payload);
      if (xssCheck.detected) {
        return this.createSecurityFailure('XSS attack detected', startTime);
      }

      // Step 6: Content Security Policy
      const cspCheck = await this.validateCSP(request);
      if (!cspCheck.valid) {
        return this.createSecurityFailure('CSP violation', startTime);
      }

      // All security checks passed
      const result = this.createSecuritySuccess(startTime);
      
      // Log security event
      await this.logSecurityEvent(request, result);
      
      return result;

    } catch (error) {
      console.error('Error in API security validation:', error);
      return this.createSecurityFailure('Security validation error', startTime);
    }
  }

  private async validateAPIKey(apiKey: string): Promise<APIKeyValidation> {
    if (!apiKey) {
      return { valid: false, reason: 'No API key provided' };
    }

    const keyInfo = await this.apiKeyManager.validateKey(apiKey);
    
    if (!keyInfo.valid) {
      return { valid: false, reason: 'Invalid API key' };
    }

    if (keyInfo.expired) {
      return { valid: false, reason: 'API key expired' };
    }

    if (keyInfo.revoked) {
      return { valid: false, reason: 'API key revoked' };
    }

    return {
      valid: true,
      keyInfo: {
        userId: keyInfo.userId,
        permissions: keyInfo.permissions,
        rateLimit: keyInfo.rateLimit,
        expiresAt: keyInfo.expiresAt
      }
    };
  }

  private async checkRateLimit(request: APIRequest): Promise<RateLimitCheck> {
    const keyInfo = await this.apiKeyManager.getKeyInfo(request.apiKey);
    const currentUsage = await this.rateLimiter.getCurrentUsage(request.apiKey);
    
    const limit = keyInfo.rateLimit;
    const window = 60000; // 1 minute window
    
    if (currentUsage.count >= limit.count && 
        Date.now() - currentUsage.windowStart < window) {
      return {
        allowed: false,
        reason: 'Rate limit exceeded',
        limit,
        currentUsage,
        resetTime: new Date(currentUsage.windowStart + window)
      };
    }

    // Update usage
    await this.rateLimiter.incrementUsage(request.apiKey);
    
    return {
      allowed: true,
      remaining: limit.count - currentUsage.count - 1,
      resetTime: new Date(currentUsage.windowStart + window)
    };
  }

  private async validateInput(payload: any): Promise<InputValidationResult> {
    const validationRules = this.getValidationRules(payload);
    const validationResults = [];

    for (const [field, rules] of Object.entries(validationRules)) {
      const value = payload[field];
      const fieldValidation = await this.validateField(value, rules);
      validationResults.push({ field, ...fieldValidation });
    }

    const failedValidations = validationResults.filter(r => !r.valid);
    
    return {
      valid: failedValidations.length === 0,
      results: validationResults,
      errors: failedValidations.map(f => `${f.field}: ${f.reason}`)
    };
  }

  private async validateField(value: any, rules: ValidationRule[]): Promise<FieldValidationResult> {
    for (const rule of rules) {
      const validation = await this.applyValidationRule(value, rule);
      if (!validation.valid) {
        return {
          valid: false,
          reason: validation.reason,
          rule: rule.type
        };
      }
    }

    return { valid: true, reason: 'All validation rules passed' };
  }

  private async applyValidationRule(value: any, rule: ValidationRule): Promise<RuleValidationResult> {
    switch (rule.type) {
      case 'required':
        return { valid: value !== undefined && value !== null && value !== '', reason: 'Field is required' };
      
      case 'type':
        return { valid: typeof value === rule.expectedType, reason: `Expected type: ${rule.expectedType}` };
      
      case 'length':
        if (typeof value === 'string') {
          const valid = value.length >= rule.min && value.length <= rule.max;
          return { valid, reason: `Length must be between ${rule.min} and ${rule.max}` };
        }
        return { valid: true, reason: 'Not a string field' };
      
      case 'pattern':
        if (typeof value === 'string') {
          const regex = new RegExp(rule.pattern);
          return { valid: regex.test(value), reason: `Pattern mismatch: ${rule.pattern}` };
        }
        return { valid: true, reason: 'Not a string field' };
      
      case 'range':
        if (typeof value === 'number') {
          const valid = value >= rule.min && value <= rule.max;
          return { valid, reason: `Value must be between ${rule.min} and ${rule.max}` };
        }
        return { valid: true, reason: 'Not a number field' };
      
      default:
        return { valid: true, reason: 'Unknown validation rule' };
    }
  }

  private async checkSQLInjection(payload: any): Promise<SQLInjectionCheck> {
    const sqlPatterns = [
      /(\b(SELECT|INSERT|UPDATE|DELETE|DROP|CREATE|ALTER|EXEC|UNION)\b)/i,
      /(\b(OR|AND)\b\s+\d+\s*=\s*\d+)/i,
      /(\b(OR|AND)\b\s+['"]?\w+['"]?\s*=\s*['"]?\w+['"]?)/i,
      /(--|\/\*|\*\/)/,
      /(\b(WAITFOR|DELAY)\b)/i
    ];

    const payloadString = JSON.stringify(payload);
    
    for (const pattern of sqlPatterns) {
      if (pattern.test(payloadString)) {
        return {
          detected: true,
          pattern: pattern.source,
          severity: 'high',
          recommendation: 'Sanitize input and use parameterized queries'
        };
      }
    }

    return { detected: false, severity: 'none' };
  }

  private async checkXSS(payload: any): Promise<XSSCheck> {
    const xssPatterns = [
      /<script\b[^<]*(?:(?!<\/script>)<[^<]*)*<\/script>/gi,
      /javascript:/gi,
      /on\w+\s*=/gi,
      /<iframe\b[^<]*(?:(?!<\/iframe>)<[^<]*)*<\/iframe>/gi,
      /<object\b[^<]*(?:(?!<\/object>)<[^<]*)*<\/object>/gi
    ];

    const payloadString = JSON.stringify(payload);
    
    for (const pattern of xssPatterns) {
      if (pattern.test(payloadString)) {
        return {
          detected: true,
          pattern: pattern.source,
          severity: 'high',
          recommendation: 'Sanitize HTML input and encode output'
        };
      }
    }

    return { detected: false, severity: 'none' };
  }

  private async validateCSP(request: APIRequest): Promise<CSPValidation> {
    // Check Content Security Policy headers
    const cspHeader = request.headers['content-security-policy'];
    
    if (!cspHeader) {
      return { valid: false, reason: 'Missing CSP header' };
    }

    // Validate CSP directives
    const cspValidation = await this.validateCSPDirectives(cspHeader);
    
    return {
      valid: cspValidation.valid,
      reason: cspValidation.reason,
      violations: cspValidation.violations
    };
  }

  private createSecuritySuccess(startTime: number): SecurityValidationResult {
    return {
      secure: true,
      reason: 'All security checks passed',
      processingTime: Date.now() - startTime,
      timestamp: new Date(),
      recommendations: []
    };
  }

  private createSecurityFailure(reason: string, startTime: number): SecurityValidationResult {
    return {
      secure: false,
      reason,
      processingTime: Date.now() - startTime,
      timestamp: new Date(),
      recommendations: this.getSecurityRecommendations(reason)
    };
  }

  private getSecurityRecommendations(reason: string): string[] {
    const recommendations: { [key: string]: string[] } = {
      'Invalid API key': ['Rotate API keys regularly', 'Use strong key generation', 'Implement key expiration'],
      'Rate limit exceeded': ['Implement exponential backoff', 'Use rate limiting headers', 'Monitor usage patterns'],
      'Input validation failed': ['Implement strict input validation', 'Use allowlist approach', 'Sanitize all inputs'],
      'SQL injection detected': ['Use parameterized queries', 'Implement input sanitization', 'Use ORM with built-in protection'],
      'XSS attack detected': ['Implement output encoding', 'Use CSP headers', 'Sanitize HTML input'],
      'CSP violation': ['Review CSP policy', 'Test CSP implementation', 'Monitor CSP violations']
    };

    return recommendations[reason] || ['Review security configuration', 'Implement additional security measures'];
  }

  private getValidationRules(payload: any): { [key: string]: ValidationRule[] } {
    // Define validation rules for different fields
    const rules: { [key: string]: ValidationRule[] } = {};
    
    for (const [field, value] of Object.entries(payload)) {
      if (typeof value === 'string') {
        rules[field] = [
          { type: 'required' },
          { type: 'length', min: 1, max: 1000 },
          { type: 'pattern', pattern: '^[a-zA-Z0-9\\s\\-_.,!?]+$' }
        ];
      } else if (typeof value === 'number') {
        rules[field] = [
          { type: 'required' },
          { type: 'range', min: 0, max: 999999 }
        ];
      } else if (typeof value === 'boolean') {
        rules[field] = [
          { type: 'required' },
          { type: 'type', expectedType: 'boolean' }
        ];
      }
    }
    
    return rules;
  }

  private async logSecurityEvent(request: APIRequest, result: SecurityValidationResult): Promise<void> {
    const logEntry = {
      timestamp: new Date(),
      request: {
        method: request.method,
        endpoint: request.endpoint,
        userId: request.userId,
        ipAddress: request.ipAddress
      },
      result,
      metadata: {
        userAgent: request.userAgent,
        correlationId: request.correlationId
      }
    };

    console.log('Security event logged:', logEntry);
  }

  // Placeholder methods for implementation
  private async validateCSPDirectives(cspHeader: string): Promise<any> {
    return { valid: true, reason: 'CSP directives valid' };
  }
}

interface APIRequest {
  method: string;
  endpoint: string;
  apiKey: string;
  payload: any;
  headers: { [key: string]: string };
  userId: string;
  ipAddress: string;
  userAgent: string;
  correlationId: string;
}

interface SecurityValidationResult {
  secure: boolean;
  reason: string;
  processingTime: number;
  timestamp: Date;
  recommendations: string[];
}

interface APIKeyValidation {
  valid: boolean;
  reason?: string;
  keyInfo?: {
    userId: string;
    permissions: string[];
    rateLimit: RateLimit;
    expiresAt: Date;
  };
}

interface RateLimitCheck {
  allowed: boolean;
  reason?: string;
  limit?: RateLimit;
  currentUsage?: Usage;
  remaining?: number;
  resetTime?: Date;
}

interface InputValidationResult {
  valid: boolean;
  results: FieldValidationResult[];
  errors: string[];
}

interface FieldValidationResult {
  field: string;
  valid: boolean;
  reason: string;
  rule?: string;
}

interface RuleValidationResult {
  valid: boolean;
  reason: string;
}

interface ValidationRule {
  type: string;
  min?: number;
  max?: number;
  pattern?: string;
  expectedType?: string;
}

interface SQLInjectionCheck {
  detected: boolean;
  pattern?: string;
  severity: string;
  recommendation?: string;
}

interface XSSCheck {
  detected: boolean;
  pattern?: string;
  severity: string;
  recommendation?: string;
}

interface CSPValidation {
  valid: boolean;
  reason: string;
  violations?: any[];
}

interface RateLimit {
  count: number;
  window: number;
}

interface Usage {
  count: number;
  windowStart: number;
}
```

---

## 🔗 Próximos Pasos

### **Después de dominar Security Architecture:**
- [Crisis Monitoring](06-monitoring-crisis.md)
- [Extreme Scalability](07-scalability-extreme.md)

---

*Contenido del Módulo 10: Arquitectura de Sistemas Críticos*  
*Archivo: 05-security-architecture.md*
