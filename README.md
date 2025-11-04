# Building Energy Audit Platform

A commercial building energy efficiency platform that tracks consumption, identifies savings opportunities, and manages retrofit projects for improved sustainability and cost reduction.

## Overview

Commercial buildings consume significant energy, often with substantial waste and inefficiencies. This platform provides comprehensive energy auditing capabilities, monitoring consumption patterns, conducting efficiency analyses, recommending improvements, and tracking retrofit implementation for measurable savings.

## Features

### Energy Consumption Monitoring
- Track electricity, gas, and water usage
- Real-time consumption data
- Historical usage analysis
- Peak demand identification
- Utility bill tracking

### Efficiency Audits
- Comprehensive building assessments
- HVAC system evaluation
- Lighting efficiency analysis
- Insulation and envelope testing
- Equipment performance reviews

### Improvement Recommendations
- Prioritized upgrade suggestions
- Cost-benefit analysis
- ROI calculations
- Payback period estimates
- Energy savings projections

### Retrofit Project Management
- Project planning and scheduling
- Contractor coordination
- Budget tracking
- Implementation monitoring
- Completion verification

### Savings Measurement
- Before/after comparisons
- Actual vs projected savings
- Energy cost reduction tracking
- Carbon footprint reduction
- Performance reporting

## Smart Contract Architecture

The `energy-auditor` contract handles:

- **Building Registration**: Register commercial buildings with baseline data
- **Consumption Tracking**: Record monthly energy usage
- **Audit Management**: Schedule and document efficiency audits
- **Recommendation System**: Store improvement suggestions with priorities
- **Project Tracking**: Manage retrofit project lifecycle
- **Savings Verification**: Calculate and verify energy savings
- **Certification**: Track energy efficiency certifications
- **Reporting**: Generate comprehensive energy reports

## Technical Specifications

### Data Structures

**Building Profile**
- Building ID
- Owner/manager
- Square footage
- Building type
- Baseline consumption
- Registration date

**Consumption Record**
- Building ID
- Month/year
- Electricity usage (kWh)
- Gas usage (therms)
- Water usage (gallons)
- Total cost

**Audit Report**
- Audit ID
- Building ID
- Audit date
- Auditor credentials
- Findings summary
- Efficiency score

**Improvement Recommendation**
- Recommendation ID
- Building ID
- Category (HVAC, lighting, etc.)
- Estimated cost
- Projected savings
- Priority level
- Implementation status

**Retrofit Project**
- Project ID
- Building ID
- Project description
- Budget
- Start/completion dates
- Actual cost
- Measured savings

### Core Functions

1. **register-building**: Add building to platform
2. **record-consumption**: Log monthly energy usage
3. **conduct-audit**: Document efficiency assessment
4. **add-recommendation**: Suggest improvements
5. **start-retrofit-project**: Begin implementation
6. **complete-project**: Finish with savings data
7. **calculate-savings**: Measure energy reduction
8. **get-efficiency-score**: Retrieve building rating
9. **generate-report**: Create comprehensive summary
10. **certify-building**: Award efficiency certification

## Getting Started

### Prerequisites
- Clarinet CLI
- Node.js (v14+)
- Git

### Installation

```bash
git clone https://github.com/azeezlawal4375552/Building-energy-audit.git
cd Building-energy-audit
npm install
clarinet check
```

### Testing

```bash
npm test
```

### Deployment

```bash
clarinet deploy --testnet
```

## Usage Example

```clarity
;; Register building
(contract-call? .energy-auditor register-building u50000 "office" u100000)

;; Record monthly consumption
(contract-call? .energy-auditor record-consumption building-id u2025 u1 u15000 u500 u10000)

;; Conduct audit
(contract-call? .energy-auditor conduct-audit building-id "ASHRAE-12345" "HVAC inefficient")

;; Add recommendation
(contract-call? .energy-auditor add-recommendation building-id "HVAC" u50000 u15000 u1)

;; Start retrofit project
(contract-call? .energy-auditor start-retrofit-project building-id "HVAC upgrade" u55000)

;; Calculate savings
(contract-call? .energy-auditor calculate-savings building-id)
```

## Security Considerations

- Owner authorization required for building modifications
- Audit trail for all consumption data
- Verified auditor credentials
- Project budget controls
- Savings validation mechanisms

## Compliance Features

- Energy Star certification tracking
- LEED documentation support
- Local energy code compliance
- Utility rebate eligibility tracking
- Carbon credit calculations

## Roadmap

- [ ] IoT sensor integration for real-time monitoring
- [ ] AI-powered anomaly detection
- [ ] Automated recommendation prioritization
- [ ] Contractor marketplace integration
- [ ] Grant/rebate application assistance
- [ ] Benchmarking against similar buildings
- [ ] Mobile inspection app
- [ ] Weather-normalized consumption analysis

## Contributing

Contributions welcome! Please submit pull requests.

## License

MIT License

## Support

For support:
- GitHub Issues
- Email: support@energyaudit.com
- Docs: https://docs.energyaudit.com

## Disclaimer

This platform provides energy analysis tools but does not replace professional engineering assessments. Consult qualified energy auditors for official certifications.
