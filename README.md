<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Tsinghua Unigroup Emergency Restructuring Plan</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
    <style>
        body {
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
            background-color: #FFFFFF;
        }
        .card {
            background-color: white;
            border: 1px solid #E5E7EB;
            border-radius: 1.25rem;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.05);
            transition: all 0.3s cubic-bezier(0.25, 0.8, 0.25, 1);
            overflow: hidden;
            position: relative;
        }
        .card:hover {
            box-shadow: 0 8px 24px rgba(0, 0, 0, 0.08);
        }
        .highlight-gradient-blue {
            background: linear-gradient(135deg, rgba(59, 130, 246, 0), rgba(59, 130, 246, 0.05));
        }
        .highlight-gradient-green {
            background: linear-gradient(135deg, rgba(34, 197, 94, 0), rgba(34, 197, 94, 0.05));
        }
        .highlight-gradient-amber {
            background: linear-gradient(135deg, rgba(245, 158, 11, 0), rgba(245, 158, 11, 0.05));
        }
        .highlight-gradient-purple {
            background: linear-gradient(135deg, rgba(168, 85, 247, 0), rgba(168, 85, 247, 0.05));
        }
        .highlight-gradient-red {
            background: linear-gradient(135deg, rgba(239, 68, 68, 0), rgba(239, 68, 68, 0.05));
        }
    </style>
</head>
<body class="bg-white">
    <div class="max-w-7xl mx-auto p-4 md:p-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-4 md:gap-6">

            <!-- Title Card -->
            <div class="card md:col-span-4 p-8 flex flex-col justify-center">
                <div class="absolute top-0 left-0 w-full h-full highlight-gradient-blue"></div>
                <div class="relative">
                    <div class="text-sm font-semibold text-blue-600 tracking-wider">TSINGHUA UNIGROUP</div>
                    <div class="text-4xl md:text-5xl font-bold text-gray-800 mt-2">Emergency Restructuring Plan</div>
                    <div class="text-xl text-gray-500 mt-4">Plan for Overcoming Insolvency</div>
                </div>
            </div>

            <!-- Executive Summary -->
            <div class="card md:col-span-4 p-8 flex flex-col">
                <div class="absolute top-0 left-0 w-full h-full highlight-gradient-purple"></div>
                <div class="relative flex-grow">
                    <div class="text-2xl font-bold text-gray-800">Executive Summary</div>
                    <div class="mt-6 space-y-4 text-gray-600">
                        <p>Tsinghua Unigroup is facing an unprecedented financial crisis, with total liabilities reaching <span class="font-bold text-red-500">RMB 202.9 Billion</span>, total assets of RMB 296.6 Billion, and negative net assets of RMB 44.2 Billion. The liquidity crisis is particularly severe, with <span class="font-bold text-red-500">RMB 80 Billion</span> in debt maturing within one year, while current assets cover only 30% of total liabilities.</p>
                        <p>This emergency plan outlines three specific, time-bound measures designed to stabilize the company's financial position within 90 days while maximizing value for all stakeholders.</p>
                    </div>
                </div>
            </div>

            <!-- Key Metrics Cards -->
            <div class="card md:col-span-2 p-6 flex flex-col justify-center items-center text-center">
                 <div class="absolute top-0 left-0 w-full h-full highlight-gradient-red"></div>
                 <div class="relative">
                    <div class="text-6xl font-bold text-red-500">202.9<span class="text-3xl ml-1">B</span></div>
                    <div class="text-gray-600 mt-2">Total Liabilities (RMB)</div>
                 </div>
            </div>
            <div class="card md:col-span-2 p-6 flex flex-col justify-center items-center text-center">
                <div class="absolute top-0 left-0 w-full h-full highlight-gradient-amber"></div>
                <div class="relative">
                    <div class="text-6xl font-bold text-amber-500">80<span class="text-3xl ml-1">B</span></div>
                    <div class="text-gray-600 mt-2">Debt Due Within 1 Year (RMB)</div>
                </div>
            </div>

            <!-- Expected Outcomes -->
            <div class="card md:col-span-4 p-8">
                <div class="absolute top-0 left-0 w-full h-full highlight-gradient-green"></div>
                <div class="relative">
                    <div class="text-2xl font-bold text-gray-800">Expected Outcomes</div>
                    <div class="mt-6 grid grid-cols-1 md:grid-cols-3 gap-6">
                        <div class="bg-green-50 rounded-lg p-6 flex flex-col items-center text-center">
                            <i class="fa-solid fa-sack-dollar text-4xl text-green-500"></i>
                            <div class="text-4xl font-bold text-green-600 mt-4">36<span class="text-xl ml-1">B</span></div>
                            <div class="text-gray-600 mt-2">Immediate Cash Flow from<br>Asset Liquidation (RMB)</div>
                        </div>
                        <div class="bg-green-50 rounded-lg p-6 flex flex-col items-center text-center">
                            <i class="fa-solid fa-file-invoice-dollar text-4xl text-green-500"></i>
                            <div class="text-4xl font-bold text-green-600 mt-4">88.2<span class="text-xl ml-1">B</span></div>
                            <div class="text-gray-600 mt-2">Total Debt Reduction<br>via Restructuring (RMB)</div>
                        </div>
                        <div class="bg-green-50 rounded-lg p-6 flex flex-col items-center text-center">
                            <i class="fa-solid fa-percent text-4xl text-green-500"></i>
                            <div class="text-4xl font-bold text-green-600 mt-4">30-40<span class="text-xl ml-1">%</span></div>
                            <div class="text-gray-600 mt-2">Average Creditor<br>Recovery Rate</div>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Emergency Event 1: Asset Liquidation -->
            <div class="card md:col-span-4 p-8">
                <div class="absolute top-0 left-0 w-full h-full highlight-gradient-blue"></div>
                <div class="relative">
                    <div class="flex items-center">
                        <div class="w-12 h-12 rounded-full bg-blue-100 flex items-center justify-center">
                            <i class="fa-solid fa-building-columns text-2xl text-blue-600"></i>
                        </div>
                        <div class="ml-4">
                            <div class="text-2xl font-bold text-gray-800">Emergency Event 1: Immediate Asset Liquidation</div>
                        </div>
                    </div>
                    <div class="mt-6 text-gray-600">
                        <p>This measure involves the immediate liquidation of non-core assets to generate critical cash flow for debt repayment and operating expenses. Execution will occur in three phases over 45 days.</p>
                    </div>
                    <div class="mt-6 grid grid-cols-1 md:grid-cols-3 gap-4">
                        <div class="bg-blue-50 rounded-lg p-4">
                            <div class="font-bold text-blue-700">Phase 1: Asset Identification & Valuation</div>
                            <div class="text-sm text-blue-500">Days 1-7</div>
                            <div class="text-sm text-gray-600 mt-2">Comprehensive inventory and valuation of all non-core assets, including real estate, financial investments, subsidiaries, and idle equipment.</div>
                        </div>
                        <div class="bg-blue-50 rounded-lg p-4">
                            <div class="font-bold text-blue-700">Phase 2: Sales Preparation & Marketing</div>
                            <div class="text-sm text-blue-500">Days 8-21</div>
                            <div class="text-sm text-gray-600 mt-2">Preparation for synchronized sales via public auctions, private negotiations, and asset package offerings.</div>
                        </div>
                        <div class="bg-blue-50 rounded-lg p-4">
                            <div class="font-bold text-blue-700">Phase 3: Execution & Settlement</div>
                            <div class="text-sm text-blue-500">Days 22-45</div>
                            <div class="text-sm text-gray-600 mt-2">Execution of sales, completion of transactions, and fund collection through court-supervised accounts.</div>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Asset Liquidation Chart -->
            <div class="card md:col-span-4 p-8">
                <div class="relative h-80">
                    <canvas id="assetLiquidationChart"></canvas>
                </div>
            </div>

            <!-- Emergency Event 2: Debt Restructuring -->
            <div class="card md:col-span-4 p-8">
                <div class="absolute top-0 left-0 w-full h-full highlight-gradient-amber"></div>
                <div class="relative">
                    <div class="flex items-center">
                        <div class="w-12 h-12 rounded-full bg-amber-100 flex items-center justify-center">
                            <i class="fa-solid fa-handshake-angle text-2xl text-amber-600"></i>
                        </div>
                        <div class="ml-4">
                            <div class="text-2xl font-bold text-gray-800">Emergency Event 2: Debt Restructuring Negotiations</div>
                        </div>
                    </div>
                    <div class="mt-6 text-gray-600">
                        <p>This measure focuses on comprehensive debt restructuring negotiations with all creditor groups to reduce the debt burden and improve cash flow. Coordination with court-appointed administrators and the creditors' committee will occur over 60 days.</p>
                    </div>
                </div>
            </div>

            <!-- Debt Restructuring Chart -->
            <div class="card md:col-span-4 p-8">
                <div class="relative h-80">
                    <canvas id="debtRestructuringChart"></canvas>
                </div>
            </div>

            <!-- Emergency Event 3: Strategic Sales -->
            <div class="card md:col-span-4 p-8">
                <div class="absolute top-0 left-0 w-full h-full highlight-gradient-purple"></div>
                <div class="relative">
                    <div class="flex items-center">
                        <div class="w-12 h-12 rounded-full bg-purple-100 flex items-center justify-center">
                            <i class="fa-solid fa-chart-line text-2xl text-purple-600"></i>
                        </div>
                        <div class="ml-4">
                            <div class="text-2xl font-bold text-gray-800">Emergency Event 3: Strategic Asset Sales</div>
                        </div>
                    </div>
                    <div class="mt-6 text-gray-600">
                        <p>This measure involves the strategic sale of non-core business units to generate additional cash while refocusing the company on its core semiconductor operations. Execution will occur over 90 days.</p>
                    </div>
                </div>
            </div>

            <!-- Strategic Sales Table -->
            <div class="card md:col-span-4 p-8">
                <div class="relative">
                    <div class="text-xl font-bold text-gray-800 mb-4">Projected Revenue from Strategic Asset Sales</div>
                    <div class="overflow-x-auto">
                        <table class="min-w-full bg-white border border-gray-200 rounded-lg">
                            <thead>
                                <tr class="bg-purple-50">
                                    <th class="py-3 px-4 text-left text-gray-700 font-semibold border-b">Business Unit</th>
                                    <th class="py-3 px-4 text-right text-gray-700 font-semibold border-b">Est. Enterprise Value (RMB B)</th>
                                    <th class="py-3 px-4 text-right text-gray-700 font-semibold border-b">Expected Sale Price (RMB B)</th>
                                </tr>
                            </thead>
                            <tbody>
                                <tr class="hover:bg-gray-50">
                                    <td class="py-3 px-4 border-b">Happy Life Insurance</td>
                                    <td class="py-3 px-4 text-right border-b">80.0</td>
                                    <td class="py-3 px-4 text-right border-b font-medium text-purple-600">64.0</td>
                                </tr>
                                <tr class="hover:bg-gray-50">
                                    <td class="py-3 px-4 border-b">Qujing City Commercial Bank</td>
                                    <td class="py-3 px-4 text-right border-b">65.0</td>
                                    <td class="py-3 px-4 text-right border-b font-medium text-purple-600">52.0</td>
                                </tr>
                                <tr class="hover:bg-gray-50">
                                    <td class="py-3 px-4 border-b">Real Estate Division</td>
                                    <td class="py-3 px-4 text-right border-b">45.0</td>
                                    <td class="py-3 px-4 text-right border-b font-medium text-purple-600">36.0</td>
                                </tr>
                                <tr class="hover:bg-gray-50">
                                    <td class="py-3 px-4 border-b">Non-Core Tech Businesses</td>
                                    <td class="py-3 px-4 text-right border-b">25.0</td>
                                    <td class="py-3 px-4 text-right border-b font-medium text-purple-600">17.5</td>
                                </tr>
                                <tr class="bg-gray-50 font-bold">
                                    <td class="py-3 px-4 border-t-2 border-gray-200">Total</td>
                                    <td class="py-3 px-4 text-right border-t-2 border-gray-200">215.0</td>
                                    <td class="py-3 px-4 text-right border-t-2 border-gray-200 text-purple-600">169.5</td>
                                </tr>
                            </tbody>
                        </table>
                    </div>
                </div>
            </div>

            <!-- Implementation Timeline -->
            <div class="card md:col-span-4 p-8">
                <div class="absolute top-0 left-0 w-full h-full highlight-gradient-green"></div>
                <div class="relative">
                    <div class="text-2xl font-bold text-gray-800">Implementation Timeline</div>
                    <div class="mt-6 space-y-4">
                        <div class="flex">
                            <div class="flex-shrink-0 w-24 text-sm font-medium text-gray-500">Day 1-7</div>
                            <div class="flex-grow bg-green-100 rounded-lg p-4 ml-4">
                                <div class="font-semibold text-green-800">Asset Identification & Valuation</div>
                                <div class="text-sm text-green-600">Complete asset inventory and preliminary valuation</div>
                            </div>
                        </div>
                        <div class="flex">
                            <div class="flex-shrink-0 w-24 text-sm font-medium text-gray-500">Day 8-21</div>
                            <div class="flex-grow bg-green-100 rounded-lg p-4 ml-4">
                                <div class="font-semibold text-green-800">Sales Prep & Creditor Analysis</div>
                                <div class="text-sm text-green-600">Prepare asset sales and develop restructuring strategy</div>
                            </div>
                        </div>
                        <div class="flex">
                            <div class="flex-shrink-0 w-24 text-sm font-medium text-gray-500">Day 22-45</div>
                            <div class="flex-grow bg-green-100 rounded-lg p-4 ml-4">
                                <div class="font-semibold text-green-800">Phase 1 Asset Liquidation</div>
                                <div class="text-sm text-green-600">Complete first round of asset sales</div>
                            </div>
                        </div>
                        <div class="flex">
                            <div class="flex-shrink-0 w-24 text-sm font-medium text-gray-500">Day 21-50</div>
                            <div class="flex-grow bg-green-100 rounded-lg p-4 ml-4">
                                <div class="font-semibold text-green-800">Debt Restructuring Negotiations</div>
                                <div class="text-sm text-green-600">Reach agreement with creditors' committee</div>
                            </div>
                        </div>
                        <div class="flex">
                            <div class="flex-shrink-0 w-24 text-sm font-medium text-gray-500">Day 76-90</div>
                            <div class="flex-grow bg-green-100 rounded-lg p-4 ml-4">
                                <div class="font-semibold text-green-800">Strategic Asset Sales Completion</div>
                                <div class="text-sm text-green-600">Finalize and complete strategic asset sales</div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Combined Financial Impact -->
            <div class="card md:col-span-4 p-8">
                <div class="relative">
                    <div class="text-xl font-bold text-gray-800 mb-4">Combined Financial Impact</div>
                    <div class="relative h-80">
                        <canvas id="combinedImpactChart"></canvas>
                    </div>
                </div>
            </div>

            <!-- Success Metrics -->
            <div class="card md:col-span-4 p-8">
                <div class="absolute top-0 left-0 w-full h-full highlight-gradient-blue"></div>
                <div class="relative">
                    <div class="text-2xl font-bold text-gray-800">Success Metrics</div>
                    <div class="mt-6 grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
                        <div class="bg-white border border-blue-100 rounded-lg p-6">
                            <div class="flex items-center">
                                <i class="fa-solid fa-circle-check text-2xl text-blue-500"></i>
                                <div class="ml-3">
                                    <div class="font-semibold text-gray-800">Cash Generation</div>
                                    <div class="text-sm text-gray-600">Achieve total cash inflow of RMB 297.92 Billion</div>
                                </div>
                            </div>
                        </div>
                        <div class="bg-white border border-blue-100 rounded-lg p-6">
                            <div class="flex items-center">
                                <i class="fa-solid fa-circle-check text-2xl text-blue-500"></i>
                                <div class="ml-3">
                                    <div class="font-semibold text-gray-800">Debt Reduction</div>
                                    <div class="text-sm text-gray-600">Reduce total debt below RMB 60 Billion</div>
                                </div>
                            </div>
                        </div>
                        <div class="bg-white border border-blue-100 rounded-lg p-6">
                            <div class="flex items-center">
                                <i class="fa-solid fa-circle-check text-2xl text-blue-500"></i>
                                <div class="ml-3">
                                    <div class="font-semibold text-gray-800">Liquidity</div>
                                    <div class="text-sm text-gray-600">Achieve positive cash flow within 90 days</div>
                                </div>
                            </div>
                        </div>
                        <div class="bg-white border border-blue-100 rounded-lg p-6">
                            <div class="flex items-center">
                                <i class="fa-solid fa-circle-check text-2xl text-blue-500"></i>
                                <div class="ml-3">
                                    <div class="font-semibold text-gray-800">Creditor Recovery</div>
                                    <div class="text-sm text-gray-600">Achieve 30-40% average recovery rate</div>
                                </div>
                            </div>
                        </div>
                        <div class="bg-white border border-blue-100 rounded-lg p-6">
                            <div class="flex items-center">
                                <i class="fa-solid fa-circle-check text-2xl text-blue-500"></i>
                                <div class="ml-3">
                                    <div class="font-semibold text-gray-800">Operational Stability</div>
                                    <div class="text-sm text-gray-600">Maintain uninterrupted core semiconductor ops</div>
                                </div>
                            </div>
                        </div>
                        <div class="bg-white border border-blue-100 rounded-lg p-6">
                            <div class="flex items-center">
                                <i class="fa-solid fa-circle-check text-2xl text-blue-500"></i>
                                <div class="ml-3">
                                    <div class="font-semibold text-gray-800">Stakeholder Approval</div>
                                    <div class="text-sm text-gray-600">Secure court approval and creditor acceptance</div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Conclusion -->
            <div class="card md:col-span-4 p-8">
                <div class="absolute top-0 left-0 w-full h-full highlight-gradient-purple"></div>
                <div class="relative">
                    <div class="text-2xl font-bold text-gray-800">Conclusion</div>
                    <div class="mt-6 text-gray-600">
                        <p>The emergency plan outlined above provides a comprehensive, time-bound approach to resolving Tsinghua Unigroup’s immediate financial crisis. Through the coordinated execution of asset liquidation, debt restructuring, and strategic asset sales, the company can achieve financial stability while preserving its core semiconductor capabilities.</p>
                        <p class="mt-4">Success depends on rapid execution within the 90-day window, effective communication with all stakeholders, court supervision, and professional management of complex transactions.</p>
                    </div>
                </div>
            </div>

        </div>
    </div>
</body>
<script>
    // Asset Liquidation Chart
    const assetCtx = document.getElementById('assetLiquidationChart').getContext('2d');
    new Chart(assetCtx, {
        type: 'bar',
        data: {
            labels: ['Real Estate', 'Financial Investments', 'Non-Core Subsidiaries', 'Idle Equipment/Inventory'],
            datasets: [{
                label: 'Estimated Value (RMB B)',
                data: [45.0, 130.0, 25.0, 5.0],
                backgroundColor: 'rgba(59, 130, 246, 0.2)',
                borderColor: 'rgba(59, 130, 246, 1)',
                borderWidth: 1
            }, {
                label: 'Expected Sale Price (RMB B)',
                data: [36.0, 104.0, 17.5, 3.5],
                backgroundColor: 'rgba(59, 130, 246, 0.6)',
                borderColor: 'rgba(59, 130, 246, 1)',
                borderWidth: 1
            }]
        },
        options: {
            maintainAspectRatio: false,
            responsive: true,
            plugins: {
                title: {
                    display: true,
                    text: 'Expected Revenue from Asset Liquidation',
                    font: { size: 16, weight: 'bold' },
                    color: '#374151'
                },
                legend: {
                    position: 'top',
                }
            },
            scales: {
                y: {
                    beginAtZero: true,
                    title: {
                        display: true,
                        text: 'Amount (RMB Billion)'
                    }
                }
            }
        }
    });

    // Debt Restructuring Chart
    const debtCtx = document.getElementById('debtRestructuringChart').getContext('2d');
    new Chart(debtCtx, {
        type: 'bar',
        data: {
            labels: ['Bank Loans', 'Corporate Bonds', 'Trade Creditors', 'Other Liabilities'],
            datasets: [{
                label: 'Pre-Restructuring Debt (RMB B)',
                data: [80.0, 100.0, 20.0, 2.9],
                backgroundColor: 'rgba(245, 158, 11, 0.2)',
                borderColor: 'rgba(245, 158, 11, 1)',
                borderWidth: 1
            }, {
                label: 'Post-Restructuring Debt (RMB B)',
                data: [56.0, 65.0, 10.0, 2.0],
                backgroundColor: 'rgba(245, 158, 11, 0.6)',
                borderColor: 'rgba(245, 158, 11, 1)',
                borderWidth: 1
            }]
        },
        options: {
            maintainAspectRatio: false,
            responsive: true,
            plugins: {
                title: {
                    display: true,
                    text: 'Debt Restructuring Comparison',
                    font: { size: 16, weight: 'bold' },
                    color: '#374151'
                },
                legend: {
                    position: 'top',
                }
            },
            scales: {
                y: {
                    beginAtZero: true,
                    title: {
                        display: true,
                        text: 'Amount (RMB Billion)'
                    }
                }
            }
        }
    });

    // Combined Impact Chart
    const combinedCtx = document.getElementById('combinedImpactChart').getContext('2d');
    new Chart(combinedCtx, {
        type: 'bar',
        data: {
            labels: ['Asset Liquidation', 'Debt Restructuring', 'Strategic Asset Sales'],
            datasets: [{
                label: 'Immediate Cash Flow (RMB B)',
                data: [145.7, 0, 152.22],
                backgroundColor: 'rgba(34, 197, 94, 0.6)',
                borderColor: 'rgba(34, 197, 94, 1)',
                borderWidth: 1
            }, {
                label: 'Debt Reduction (RMB B)',
                data: [80.0, 69.9, 100.0],
                backgroundColor: 'rgba(168, 85, 247, 0.6)',
                borderColor: 'rgba(168, 85, 247, 1)',
                borderWidth: 1
            }]
        },
        options: {
            maintainAspectRatio: false,
            responsive: true,
            plugins: {
                title: {
                    display: true,
                    text: 'Combined Financial Impact of Three Measures',
                    font: { size: 16, weight: 'bold' },
                    color: '#374151'
                },
                legend: {
                    position: 'top',
                }
            },
            scales: {
                y: {
                    beginAtZero: true,
                    title: {
                        display: true,
                        text: 'Amount (RMB Billion)'
                    }
                }
            }
        }
    });
</script>
</html>
