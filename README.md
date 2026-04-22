# البيانات | Information
- الاسم: خلود مهيب مهيوب
- التخصص: تقنية معلومات

  # ملخص التكليف | Assignment Summary
  تنفيذ تطبيق Flutter يوضح التنقل بين الشاشات باستخدام Navigator.push و Navigator.pop مع إنشاء شاشة رئيسية وشاشة تفاصيل لكل خدمة.
كما يشمل التكليف تمرير البيانات بين الشاشات وإرجاع نتيجة (مثل تأكيد الحجز) وعرضها في الشاشة الرئيسية.

# التقرير التقني | Technical Report
تم في هذا المشروع استخدام إطار Flutter لبناء واجهة مستخدم متجاوبة وجذابة، حيث تم الاعتماد على Widgets مثل Column وRow وCard لتنظيم العناصر بشكل متناسق.
تم تطبيق مفهوم التنقل (Navigation) باستخدام:
- Navigator.push() للانتقال من الشاشة الرئيسية (HomeScreen) إلى شاشة التفاصيل (DetailsScreen).
- Navigator.pop() للرجوع إلى الشاشة السابقة مع تمرير نتيجة مثل (تم تأكيد الحجز).

  آلية التنقل تعمل كـ Stack:
عند الضغط على زر "حجز الخدمة" يتم Push لشاشة التفاصيل
عند الضغط على "تأكيد الخدمة" يتم Pop مع إرجاع رسالة
الشاشة الرئيسية تستقبل النتيجة وتعرضها باستخدام SnackBar

# الكود الكامل |Full Code
```dart
import 'package:flutter/material.dart';

void main() {
  runApp(const FreelaxApp());
}

class FreelaxApp extends StatelessWidget {
  const FreelaxApp({super.key});

  @override
  Widget build(BuildContext context) {
    final colors = ColorScheme.fromSeed(seedColor: Colors.indigo);

    return Directionality(
      textDirection: TextDirection.rtl,
      child: MaterialApp(
        debugShowCheckedModeBanner: false,
        title: 'Freelax Services',
        theme: ThemeData(
          useMaterial3: true,
          colorScheme: colors,
          scaffoldBackgroundColor: const Color(0xFFF5F7FB),
          fontFamily: 'Arial',
          cardTheme: CardThemeData(
            elevation: 8,
            color: Colors.white,
            margin: EdgeInsets.zero,
            shape: RoundedRectangleBorder(
              borderRadius: BorderRadius.circular(24),
            ),
          ),
          elevatedButtonTheme: ElevatedButtonThemeData(
            style: ElevatedButton.styleFrom(
              backgroundColor: colors.primary,
              foregroundColor: colors.onPrimary,
              minimumSize: Size.zero,
              padding: const EdgeInsets.symmetric(horizontal: 20, vertical: 12),
              tapTargetSize: MaterialTapTargetSize.shrinkWrap,
              shape: RoundedRectangleBorder(
                borderRadius: BorderRadius.circular(16),
              ),
              textStyle: const TextStyle(
                fontSize: 15,
                fontWeight: FontWeight.bold,
              ),
            ),
          ),
          outlinedButtonTheme: OutlinedButtonThemeData(
            style: OutlinedButton.styleFrom(
              foregroundColor: colors.primary,
              minimumSize: Size.zero,
              padding: const EdgeInsets.symmetric(horizontal: 20, vertical: 12),
              tapTargetSize: MaterialTapTargetSize.shrinkWrap,
              side: BorderSide(color: colors.primary.withOpacity(0.35)),
              shape: RoundedRectangleBorder(
                borderRadius: BorderRadius.circular(16),
              ),
              textStyle: const TextStyle(
                fontSize: 15,
                fontWeight: FontWeight.bold,
              ),
            ),
          ),
        ),
        home: const HomeScreen(),
      ),
    );
  }
}

class ServiceModel {
  final String title;
  final String description;
  final String clientName;
  final String price;
  final IconData icon;
  final Color color;

  const ServiceModel({
    required this.title,
    required this.description,
    required this.clientName,
    required this.price,
    required this.icon,
    required this.color,
  });
}

class HomeScreen extends StatelessWidget {
  const HomeScreen({super.key});

  static const List<ServiceModel> services = [
    ServiceModel(
      title: 'إدارة حسابات التواصل الاجتماعي',
      description:
          'إدارة الحسابات والتفاعل مع الجمهور وصناعة محتوى يومي بشكل احترافي.',
      clientName: 'عميل شركة Freelax',
      price: '500 ريال',
      icon: Icons.groups_outlined,
      color: Color(0xFF4F46E5),
    ),
    ServiceModel(
      title: 'كتابة المحتوى',
      description:
          'كتابة محتوى تسويقي وإبداعي مناسب للمنصات الرقمية وهوية النشاط.',
      clientName: 'عميل شركة Freelax',
      price: '350 ريال',
      icon: Icons.edit_note_outlined,
      color: Color(0xFF0EA5E9),
    ),
  ];

  Future<void> openDetails(BuildContext context, ServiceModel service) async {
    final result = await Navigator.push(
      context,
      MaterialPageRoute(
        builder: (context) => ServiceDetailsScreen(service: service),
      ),
    );

    if (result != null && context.mounted) {
      ScaffoldMessenger.of(context).showSnackBar(
        SnackBar(
          content: Text(
            result.toString(),
            textAlign: TextAlign.center,
          ),
          behavior: SnackBarBehavior.floating,
          width: 270,
          backgroundColor: Colors.green,
          duration: const Duration(seconds: 2),
          shape: RoundedRectangleBorder(
            borderRadius: BorderRadius.circular(12),
          ),
        ),
      );
    }
  }

  @override
  Widget build(BuildContext context) {
    final width = MediaQuery.of(context).size.width;
    final bool isWide = width >= 760;

    return Scaffold(
      body: SafeArea(
        child: Center(
          child: SingleChildScrollView(
            padding: const EdgeInsets.all(20),
            child: ConstrainedBox(
              constraints: const BoxConstraints(maxWidth: 920),
              child: Column(
                children: [
                  ConstrainedBox(
                    constraints: const BoxConstraints(maxWidth: 620),
                    child: Card(
                      child: Padding(
                        padding: const EdgeInsets.symmetric(
                          horizontal: 24,
                          vertical: 22,
                        ),
                        child: const Column(
                          mainAxisSize: MainAxisSize.min,
                          children: [
                            Text(
                              'أهلاً وسهلاً في شركة Freelax',
                              textAlign: TextAlign.center,
                              style: TextStyle(
                                fontSize: 24,
                                fontWeight: FontWeight.bold,
                                color: Colors.indigo,
                              ),
                            ),
                            SizedBox(height: 10),
                            Text(
                              'اختر الخدمة المناسبة ثم اضغط على حجز الخدمة للانتقال إلى صفحة التفاصيل.',
                              textAlign: TextAlign.center,
                              style: TextStyle(
                                fontSize: 14,
                                color: Colors.black54,
                                height: 1.7,
                              ),
                            ),
                          ],
                        ),
                      ),
                    ),
                  ),
                  const SizedBox(height: 20),
                  const Align(
                    alignment: Alignment.centerRight,
                    child: Text(
                      'خدماتنا',
                      textAlign: TextAlign.center,
                      style: TextStyle(
                        fontSize: 21,
                        fontWeight: FontWeight.bold,
                        color: Colors.black87,
                      ),
                    ),
                  ),
                  const SizedBox(height: 14),
                  isWide
                      ? Row(
                          crossAxisAlignment: CrossAxisAlignment.start,
                          children: [
                            Expanded(
                              child: ServiceBanner(
                                service: services[0],
                                onPressed: () => openDetails(context, services[0]),
                              ),
                            ),
                            const SizedBox(width: 16),
                            Expanded(
                              child: ServiceBanner(
                                service: services[1],
                                onPressed: () => openDetails(context, services[1]),
                              ),
                            ),
                          ],
                        )
                      : Column(
                          children: [
                            ServiceBanner(
                              service: services[0],
                              onPressed: () => openDetails(context, services[0]),
                            ),
                            const SizedBox(height: 16),
                            ServiceBanner(
                              service: services[1],
                              onPressed: () => openDetails(context, services[1]),
                            ),
                          ],
                        ),
                ],
              ),
            ),
          ),
        ),
      ),
    );
  }
}

class ServiceBanner extends StatelessWidget {
  final ServiceModel service;
  final VoidCallback onPressed;

  const ServiceBanner({
    super.key,
    required this.service,
    required this.onPressed,
  });

  @override
  Widget build(BuildContext context) {
    return Card(
      child: Padding(
        padding: const EdgeInsets.all(18),
        child: Column(
          children: [
            Center(
              child: Container(
                width: 58,
                height: 58,
                decoration: BoxDecoration(
                  color: service.color.withOpacity(0.10),
                  borderRadius: BorderRadius.circular(16),
                ),
                child: Icon(
                  service.icon,
                  color: service.color,
                  size: 28,
                ),
              ),
            ),
            const SizedBox(height: 14),
            Text(
              service.title,
              textAlign: TextAlign.center,
              style: const TextStyle(
                fontSize: 18,
                fontWeight: FontWeight.bold,
                height: 1.5,
              ),
            ),
            const SizedBox(height: 8),
            Text(
              service.description,
              textAlign: TextAlign.right,
              style: const TextStyle(
                fontSize: 13,
                color: Colors.black54,
                height: 1.7,
              ),
            ),
            const SizedBox(height: 16),
            Align(
              alignment: Alignment.centerRight,
              child: ElevatedButton(
                onPressed: onPressed,
                child: const Text('حجز الخدمة'),
              ),
            ),
          ],
        ),
      ),
    );
  }
}

class ServiceDetailsScreen extends StatelessWidget {
  final ServiceModel service;

  const ServiceDetailsScreen({
    super.key,
    required this.service,
  });

  void confirmBooking(BuildContext context) {
    Navigator.pop(context, 'تم تأكيد حجز خدمتك');
  }

  void goBackHome(BuildContext context) {
    Navigator.pop(context);
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: SafeArea(
        child: Center(
          child: SingleChildScrollView(
            padding: const EdgeInsets.all(20),
            child: ConstrainedBox(
              constraints: const BoxConstraints(maxWidth: 500),
              child: Card(
                child: Padding(
                  padding: const EdgeInsets.all(24),
                  child: Column(
                    crossAxisAlignment: CrossAxisAlignment.end,
                    mainAxisSize: MainAxisSize.min,
                    children: [
                      Align(
                        alignment: Alignment.centerRight,
                        child: OutlinedButton(
                          onPressed: () => goBackHome(context),
                          child: const Text('الرجوع للرئيسية'),
                        ),
                      ),
                      const SizedBox(height: 18),
                      Center(
                        child: Container(
                          width: 86,
                          height: 86,
                          decoration: BoxDecoration(
                            color: service.color.withOpacity(0.10),
                            shape: BoxShape.circle,
                          ),
                          child: Icon(
                            service.icon,
                            size: 40,
                            color: service.color,
                          ),
                        ),
                      ),
                      const SizedBox(height: 20),
                      Text(
                        service.title,
                        textAlign: TextAlign.center,
                        style: const TextStyle(
                          fontSize: 24,
                          fontWeight: FontWeight.bold,
                          height: 1.5,
                        ),
                      ),
                      const SizedBox(height: 18),
                      infoBox('اسم العميل', service.clientName),
                      const SizedBox(height: 12),
                      infoBox('السعر', service.price),
                      const SizedBox(height: 20),
                      Align(
                        alignment: Alignment.centerRight,
                        child: ElevatedButton(
                          onPressed: () => confirmBooking(context),
                          child: const Text('تأكيد الخدمة'),
                        ),
                      ),
                    ],
                  ),
                ),
              ),
            ),
          ),
        ),
      ),
    );
  }

  Widget infoBox(String title, String value) {
    return Container(
      width: double.infinity,
      padding: const EdgeInsets.symmetric(horizontal: 16, vertical: 14),
      decoration: BoxDecoration(
        color: const Color(0xFFF8FAFC),
        borderRadius: BorderRadius.circular(16),
        border: Border.all(color: const Color(0xFFE5E7EB)),
      ),
      child: Column(
        crossAxisAlignment: CrossAxisAlignment.end,
        children: [
          Text(
            title,
            textAlign: TextAlign.right,
            style: const TextStyle(
              fontSize: 13,
              color: Colors.black54,
              fontWeight: FontWeight.w600,
            ),
          ),
          const SizedBox(height: 5),
          Text(
            value,
            textAlign: TextAlign.right,
            style: const TextStyle(
              fontSize: 15,
              color: Colors.black87,
              fontWeight: FontWeight.bold,
            ),
          ),
        ],
      ),
    );
  }
}
```

# لقطة الشاشة (Screen Shoot)

[![k1.png](https://i.postimg.cc/50yjNM6B/k1.png)](https://postimg.cc/S20mD3LR)

[![k2.png](https://i.postimg.cc/hv7jTb81/k2.png)](https://postimg.cc/CnSSV8QR)

[![k3.png](https://i.postimg.cc/YqYNw1ck/k3.png)](https://postimg.cc/yk63m3Yr)
