//
// Decompiled by Jadx - 21

// By developer-krushna (https://github.com/developer-krushna/)

package com.magicgames.dessert.crush.stick.S2;

import com.magicgames.dessert.crush.stick.J1.d0;
import com.magicgames.dessert.crush.stick.R3.a;
import com.magicgames.dessert.crush.stick.n3.o;
import com.magicgames.dessert.crush.stick.u.i;
import com.magicgames.dessert.crush.stick.y7.j;

/* compiled from: com.magicgames.dessert.crush.stick */
public final class b {
    public final int a;
    public final int b;
    public final int c;
    public final int d;
    public final String e;
    public final String f;
    public final int g;
    public final String h;
    public final String i;
    public final int j;
    public final int k;
    public final String l;
    public final String m;
    public final String n;
    public final int o;
    public final int p;
    public final int q;
    public final int r;
    public final int s;
    public final String t;
    public final int u;

    public final boolean equals(Object obj) {
        if (this == obj) {
            return true;
        }
        if (!(obj instanceof b)) {
            return false;
        }
        b bVar = (b) obj;
        return this.a == bVar.a && this.b == bVar.b && this.c == bVar.c && this.d == bVar.d && j.a(this.e, bVar.e) && j.a(this.f, bVar.f) && this.g == bVar.g && j.a(this.h, bVar.h) && j.a(this.i, bVar.i) && this.j == bVar.j && this.k == bVar.k && j.a(this.l, bVar.l) && j.a(this.m, bVar.m) && j.a(this.n, bVar.n) && this.o == bVar.o && this.p == bVar.p && this.q == bVar.q && this.r == bVar.r && this.s == bVar.s && j.a(this.t, bVar.t) && this.u == bVar.u;
    }

    public final String toString() {
        StringBuilder stringBuilder = new StringBuilder("PremDataBean(coin=");
        stringBuilder.append(this.a);
        stringBuilder.append(", durian=");
        stringBuilder.append(this.b);
        stringBuilder.append(", score=");
        stringBuilder.append(this.c);
        stringBuilder.append(", amount=");
        stringBuilder.append(this.d);
        stringBuilder.append(", random=");
        stringBuilder.append(this.e);
        stringBuilder.append(", rewardType=");
        stringBuilder.append(this.f);
        stringBuilder.append(", intervalTime=");
        stringBuilder.append(this.g);
        stringBuilder.append(", rewardCash=");
        stringBuilder.append(this.h);
        stringBuilder.append(", symbol=");
        stringBuilder.append(this.i);
        stringBuilder.append(", hasNext=");
        stringBuilder.append(this.j);
        stringBuilder.append(", doubleTimes=");
        stringBuilder.append(this.k);
        stringBuilder.append(", category=");
        stringBuilder.append(this.l);
        stringBuilder.append(", amountStr=");
        stringBuilder.append(this.m);
        stringBuilder.append(", bonus=");
        stringBuilder.append(this.n);
        stringBuilder.append(", bonusCountdown=");
        stringBuilder.append(this.o);
        stringBuilder.append(", level=");
        stringBuilder.append(this.p);
        stringBuilder.append(", bonusCoin=");
        stringBuilder.append(this.q);
        stringBuilder.append(", noEarningCoin=");
        stringBuilder.append(this.r);
        stringBuilder.append(", queryDuration=");
        stringBuilder.append(this.s);
        stringBuilder.append(", sceneParams=");
        stringBuilder.append(this.t);
        stringBuilder.append(", fakerUser=");
        return a.n(stringBuilder, this.u, ")");
    }

    public b(int i, int i2, int i3, int i4, String str, String str2, int i5, String str3, String str4, int i6, int i7, String str5, String str6, String str7, int i8, int i9, int i10, int i11, int i12, String str8, int i13) {
        o.h(d0.w("85nwpsm+fto=\n", "bJTsMPfVSR9+mvo=\n", d0.w("1CfipCEx3yc=\n", "kfae07o=\n", d0.w("wiG4v3YjzIM=\n", "tUqN0U9FjFOm\n", d0.w("XrbBcqG8iDU=\n", "oUDM2hFMvvo=\n", d0.w("zxFWv2Gv6no=\n", "Lc+sEM7Q\n", d0.w("oAO603g7fFQ=\n", "vXQh3hPLqRu8eQ==\n", d0.w("Zyg/JXEsj+s=\n", "0mbNsgpfKC3QZg==\n", com.magicgames.dessert.crush.stick.p5.a.a("FUlRQR5B\n")))))))), com.magicgames.dessert.crush.stick.p5.a.a("H/eJXpKFKG0=\n"));
        this.a = i;
        this.b = i2;
        this.c = i3;
        this.d = i4;
        this.e = str;
        this.f = str2;
        this.g = i5;
        this.h = str3;
        this.i = str4;
        this.j = i6;
        this.k = i7;
        this.l = str5;
        this.m = str6;
        this.n = str7;
        this.o = i8;
        this.p = i9;
        this.q = i10;
        this.r = i11;
        this.s = i12;
        this.t = str8;
        this.u = i13;
    }

    public final int hashCode() {
        return Integer.hashCode(this.u) + d0.f(i.b(this.s, i.b(this.r, i.b(this.q, i.b(this.p, i.b(this.o, d0.f(d0.f(d0.f(i.b(this.k, i.b(this.j, d0.f(d0.f(i.b(this.g, d0.f(d0.f(i.b(this.d, i.b(this.c, i.b(this.b, Integer.hashCode(this.a) * 31, 31), 31), 31), 31, this.e), 31, this.f), 31), 31, this.h), 31, this.i), 31), 31), 31, this.l), 31, this.m), 31, this.n), 31), 31), 31), 31), 31), 31, this.t);
    }
}

// By developer-krushna (https://github.com/developer-krushna/)



Buatlah exposed baru no activity hanya module Java 8 sintaks, untuk blokir akses ke config diatas ini aplikasi setiap mau akses






Hapus blokir nya, sekarang edit return register call back nya agar saya bisa menang koin banyak logika Java game sebelumnya dengan akurat dan diterima server 


Anda adalah ahli Xposed Framework untuk Android modding. Tugas Anda: Buatlah module Xposed sederhana (no activity, hanya HookInit.java) menggunakan sintaks Java 8 lawas (hindari lambda, method reference, try-with-resources, atau fitur modern; gunakan anonymous inner class untuk hook). Module ini untuk hook class Java yang diberikan (dari decompiled APK), modifikasi nilai fields agar user bisa "menang koin banyak" atau unlimited rewards (misal coin, score, bonus jadi sangat tinggi), dengan logika akurat agar seolah-olah diterima server (mod client-side setelah constructor, tanpa merusak struktur asli).

Struktur module seperti ini:
- Package: com.example.unlimitedcoinsmod
- Import: de.robv.android.xposed.* dan android.util.Log
- Class: HookInit implements IXposedHookLoadPackage
- Di handleLoadPackage: Cek package target "com.magicgames.dessert.crush.stick", lalu hook constructor class target.
- Hook: Gunakan XposedHelpers.findAndHookConstructor dengan signature lengkap dari class (int, String, dll.).
- Di afterHookedMethod: Log nilai asli, lalu set fields penting ke nilai super tinggi (misal 999999999 untuk int, tinggi eCPM untuk double). Force flag seperti hasNext=1, doubleTimes=5. Biarkan string asli kecuali perlu.
- Tambah hook getter jika mungkin (misal getCoin return fake).
- Asumsi: Jika multiple class, hook semuanya dalam satu module.
- Output: Hanya kode Java lengkap, lalu penjelasan singkat di bawah (realitas, cara pakai, saran aman).

Class target yang perlu di-hook:
[Tempel decompiled Java code di sini, misal class PremDataBean dan/atau CoinRewardParams]




Terbaru tambahkan project sebelum nya 


sekarang edit return register call back nya agar saya bisa menang koin banyak logika Java game sebelumnya dengan akurat dan diterima server 


1.