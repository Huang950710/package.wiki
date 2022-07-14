`<dependency>
    <groupId>org.jsoup</groupId>
    <artifactId>jsoup</artifactId>
    <version>1.8.3</version>
</dependency>

package com.test;

import org.jsoup.Jsoup;
import org.jsoup.nodes.Document;
import org.jsoup.nodes.Element;
import org.jsoup.select.Elements;

import java.net.URL;
import java.util.Iterator;

public class DrugInstructions {

    public static void testUrl()throws Exception{
        //解析Url地址
        Document parse = Jsoup.parse(new URL("http://lf-bigdata-test-1:8088/cluster"), 6000);
        String title = parse.getElementsByTag("title").first().text();
        System.out.println(title);

//        Elements metricsoverview2 = parse.getElementById("metricsoverview").getElementsByClass("ui-state-default");
//
//        for (Element element : metricsoverview2) {
//            System.out.println(element.text());
//        }

        Elements tr = parse.getElementById("metricsoverview").getElementsByClass("ui-widget-content").select("tr");
        System.out.println(tr.select("td").get(4).text());
//        for (int i = 0; i < 10; i++) {
//            System.out.println(tr.get(i).text());
//        }


    }

    public static void main(String[] args) throws Exception {
        testUrl();
    }
}
`